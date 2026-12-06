---
title: "The bank file everyone calls legacy is the most honest one"
platform: HackerNoon
author: Wallace Espindola
description: "A 128-character CODA line is easier to trust than MT940 free text or a pacs.008 cut down to MT103. Ambiguity, not legacy, is the real risk."
tldr: "Fixed-width CODA statements look like legacy, but every column is defined in a public spec. The real risk in bank integrations is free text and silent truncation, like MT940's :86: field and a pacs.008 squeezed into an MT103."
tags: [fintech, banking, payments, software-architecture, java, legacy-systems, data-quality, programming]
category: Software Engineering
original: yes
---

![Abstract aurora ribbon of light with the words Read the columns](banner.png)

# The bank file everyone calls legacy is the most honest one

Wallace Espindola, Solution Architect · [GitHub](https://github.com/wallaceespindola/) · [LinkedIn](https://www.linkedin.com/in/wallaceespindola/)

**TL;DR:** Fixed-width CODA statements look like legacy, but every column is defined in a public spec. The real risk in bank integrations is free text and silent truncation, like MT940's :86: field and a pacs.008 squeezed into an MT103.

I opened `statement.coda` expecting to dislike it. It's the Belgian bank statement file in my [demystify-banking-formats](https://github.com/wallaceespindola/demystify-banking-formats) repo, a trimmed teaching sample for one day on a fictional account: 1,000.00 EUR in the morning, one credit of 250.00 from DUPONT SA, 1,250.00 at night. No tags, no XML, no separators. Six lines of exactly 128 characters, the kind of file that gets called legacy in a meeting before anyone has read it.

These are the two lines that carry the credit:

```text
21000100000000000000000000000000000000000250000241126001500001101123456789002                                      24112600100 1
2300010000BE71096123456769                     DUPONT SA                                                                     0 0
```

My first reaction was the usual one: a wall of zeros. Then I put the Febelfin specification next to it ([CODA 2.7](https://febelfin.be/media/pages/publicaties/2023/febelfin-standaarden-voor-online-bankieren/5d601609cd-1754302976/standard-coda-2.7-en.pdf), the current version) and the noise turned into columns. The first two characters say what the record is: `21` is the first part of a movement, `23` the part with the counterparty. Position 32 is the sign, `0` for a credit. Positions 33 to 47 hold the amount, `000000000250000`, with three implied decimals. Position 62 is `1`, which announces a structured communication, and after the `101` marker come the twelve digits `123456789002`, the Belgian structured reference a person would write as `+++123/4567/89002+++`. In record 23, positions 48 to 82 hold the name, padded to 35 characters.

Every column has an owner, and the owner published the rules. This is an opinion piece built on the sample files and the Java 25 examples in the repo (not on an incident at a real bank). I think the format we call legacy isn't the one I'd fear. The ones that hurt are those where meaning sits in free text, or where a limit cuts data without telling anyone.

## Reading by position is boring, and that's the point

The parser in the repo reads CODA the way the spec is written, with 1-based positions and a small `cut` helper that turns them into Java substrings. Here's the method that pulls the structured reference out of a movement record:

```java
    /** Communication type 1 in position 62, then "101" + 12 digits: the Belgian OGM/VCS reference. */
    private static String structuredReference(String line) {
        if (line.charAt(61) == '1' && cut(line, 63, 65).equals("101")) {
            return cut(line, 66, 77);
        }
        return null;
    }
```

There's no guessing in it. If position 62 isn't `1`, there's no structured reference, and the method says so with `null` instead of hunting for something that looks like one. The parser also rejects any line that isn't exactly 128 characters, so a file mangled in transit fails on its first bad line instead of producing a statement that's half right. You can put the code and the spec side by side and check them number by number.

A fixed-width file is hard for a person to read and easy for a program to read, as long as somebody wrote the positions down. Febelfin did, and keeps doing it: version 2.6 is dated February 2018 and 2.7 is the one on their site now. I may dislike the layout, but I can't misread it.

## The free-text field is where it gets slippery

Then I opened the MT940 version of the same day. MT940 is the Swift statement message, and with its tags it looks friendlier at first glance. These two lines describe the same credit:

```text
:61:2611241124CR250,00NTRFNONREF//0000000000000001
:86:DUPONT SA +++123/4567/89002+++
```

`:61:` is well defined: value date, entry date, the credit mark, the amount with a decimal comma. `:86:` is the "information to account owner" field, and it's free text. Here the counterparty name and the structured reference just sit next to each other with a space in between. No standard says where the name ends, or that a reference comes wrapped in `+++`. That's the convention of whichever bank produced the file.

The repo's `Mt940Parser` deals with it in four lines, and the class Javadoc admits the rules are one bank's dialect:

```java
        String info = pair[1];
        Matcher ogm = OGM.matcher(info);
        String reference = ogm.find() ? ogm.group(1) + ogm.group(2) + ogm.group(3) : null;
        String counterparty = ogm.reset().replaceAll("").strip();
```

It works on this sample because the reference follows the Belgian pattern and the name is "whatever is left". Now picture a bank that puts a booking text such as `SEPA CREDIT` in front of the name. The code still runs, nothing throws, and the counterparty becomes `SEPA CREDIT DUPONT SA`. Reconciliation then matches against that string, or fails to, and the cause is three files away from the symptom.

CODA gives the counterparty a range of positions. In MT940 it gets a sentence, and each bank decides the grammar.

![Open old ledger with handwritten entries in ruled columns and a white feather quill resting across the page](images/handwritten-ledger.jpg)

*Photo by [camera obscura](https://unsplash.com/@cameraobscura2000) on [Unsplash](https://unsplash.com/photos/mAcZ7DXz5QM)*

## The cut nobody sees

The payment side has the other failure, and it's quieter. The repo's sample pacs.008 (the ISO 20022 bank-to-bank payment) carries the creditor like this:

```xml
      <Cdtr>
        <Nm>Globex Corporation International Holdings LLC</Nm>
        <PstlAdr>
          <StrtNm>North Industrial Park Boulevard</StrtNm>
          <BldgNb>1200</BldgNb>
```

A small translator in the repo, `Pacs008ToMt103`, turns that into an MT103, the older Swift customer payment where party fields are lines of 35 characters. This is the creditor field it printed when I ran `make run`:

```text
:59:/123456789
Globex Corporation International Ho
North Industrial Park Boulevard 120
62701 Springfield IL US
```

The name has 45 characters, so ten fall off. Street plus building number is 36, so the last zero falls off and 1200 becomes 120.

MT103's limit is documented, and 35 characters per line is as public a rule as CODA's 128. The step in between worries me more: a translator that knows it's dropping data and has no channel to say so. On its own, the MT103 looks complete. Someone reading it downstream can't tell that `120` used to be `1200`, because the structured field they'd need to check against doesn't exist in that message anymore.

## Legacy is the wrong thing to fear

I think "legacy" carries more fear in integration work than it earns. It describes age and fashion, and neither tells you whether a field means what it says. When I look at a bank format now, I ask three questions:

1. Where does the meaning of a field live: at a position or in an element defined by a public spec, or in a convention one bank picked?
2. What happens when a value doesn't fit: does the format reject it, cut it or push it into free text?
3. If something gets cut, does anyone find out?

Sorted by those questions, the formats in the repo land like this:

![Flowchart asking where the meaning of a field lives: in CODA it is a fixed position in a 128-character record defined by the public Febelfin spec, and in camt.053 it is a named XML element such as Nm, Ref, Amt or CdtDbtInd, so a program knows where to look; in the MT940 :86: field it is free text split by one bank's own rules, and in an MT103 made from a pacs.008 it is a 35-character line cut silently unless the translator reports it, so a program has to guess or lose data](diagrams/where-meaning-lives.png)

CODA and camt.053 end up on the same side, though one is a 128-character text file and the other is ISO 20022 XML. camt.053 puts the debtor name in `Nm` and the reference in `Ref`, tagged as a structured creditor reference. CODA puts them at positions. Both tell a program where to look. MT940's `:86:` and an MT103 squeezed out of a pacs.008 land on the other side, one through free text and one through a limit nobody reports.

## What I do about it

Three habits cover it, and the repo shows each one in a few lines of JDK-only Java.

- **Parse by the spec:** write the positions or element names from the spec into the code, using the spec's own numbering, and fail on anything that doesn't match. `CodaParser` checks the 128-character length on every line and reads fields with 1-based positions, so a reviewer can verify it against the Febelfin document line by line.
- **Keep one canonical model:** CODA, MT940 and camt.053 all become the same `Statement` record, and `make run` prints `Same statement in all three formats: true`. The free-text guessing stays inside one adapter. When a bank changes its `:86:` habits, one class changes and the reconciliation code never notices.
- **Make translators report losses as data:** this is the one I'd push hardest. `Pacs008ToMt103` returns a `Result` record with the MT103 text and a list of losses next to it. The cut and the report happen in the same method:

```java
        List<String> out = new ArrayList<>();
        for (int i = 0; i < clean.length() && out.size() < maxLines; i += LINE) {
            out.add(clean.substring(i, Math.min(clean.length(), i + LINE)));
        }
        int kept = out.stream().mapToInt(String::length).sum();
        if (kept < clean.length()) {
            losses.add(":" + tag + ": " + what + " truncated, lost \"" + clean.substring(kept) + "\"");
        }
        return out;
```

And this is what came out next to the MT103 in the same run:

```text
Lost in translation:
  - :50K: structured address (StrtNm, BldgNb, PstCd, TwnNm, Ctry) flattened to free text
  - :59: name truncated, lost "ldings LLC"
  - :59: street truncated, lost "0"
  - :59: structured address (StrtNm, BldgNb, PstCd, TwnNm, Ctry) flattened to free text
  - EndToEndId INV-2026-0042 has no MT103 field (kept only if the bank maps it to :70:)
```

The translator is a teaching example and says so in its Javadoc. A real one follows the bank's rules and is more careful than mine. In a real system I'd also make the losses structured rather than strings, and route them to a person who reviews them or to a rule that holds the message. What matters is that the loss leaves the translator as data, so a silent cut becomes a visible one that can be fixed.

## Where my take breaks

I'd be overselling CODA if I stopped there. The same repo shows its limits.

- **It cuts names too:** the counterparty name in record 23 is 35 characters wide, the same width as an MT line. A longer name gets cut by the format itself, and the file won't tell you either. The width is visible in the spec, but the loss isn't visible in the data.
- **It has free text as well:** a movement can carry an unstructured communication when position 62 isn't `1`, and record type 4 is free communication. The parser in the repo skips those records. CODA isn't immune to ambiguity, but it gives the fields that matter most a fixed home.
- **It's national:** CODA is Belgian. A company with accounts in several countries also meets CFONB 120, Norma 43, CBI RH and MT940 dialects, each with its own document. One honest national file doesn't help you with the others, and that's the gap camt.053 is meant to close.
- **Defined isn't the same as easy:** three implied decimals and `DDMMYY` dates are in the spec and still easy to get wrong. The parser fails fast on a non-zero third decimal because it would rather stop than round.

The samples are also trimmed. Real CODA files carry more record types than the parser reads, and real MT940 files vary far more than one sample can show. So I'm not arguing to keep CODA forever, since camt.053 gives the same clarity with named fields and works across borders. My point is what to watch for while you move.

## Wrapping up

The file that looked oldest in the repo is the easiest to trust, because a public spec says what every column means and the parser refuses anything else. The trouble came from a free-text field whose grammar belongs to one bank, and from a translation that cut 1200 down to 120 without a word. So I'd stop sorting formats by age and start sorting them by where their meaning lives and whether they tell you when they drop something. Parse by the spec, keep one model inside and make every translator report what it loses.

Which field in your integration carries meaning that no spec defines, and who would notice if it changed? Let me know in the comments.

**Examples repository:** every example in this article (the CODA, MT940 and pacs.008 samples, the `make run` output, `CodaParser`, `Mt940Parser`, `Pacs008ToMt103` and the diagram source) is in <https://github.com/wallaceespindola/demystify-banking-formats>.

Need more tech insights?<br>
Check out my GitHub, LinkedIn, and Speaker Deck.<br>
Happy coding!

Wallace Espindola, Solution Architect

- GitHub: <https://github.com/wallaceespindola/>
- LinkedIn: <https://www.linkedin.com/in/wallaceespindola/>
- Speaker Deck: <https://speakerdeck.com/wallacese>
