---
title: "What three bank statement parsers taught me about CODA, MT940 and camt.053"
platform: Hashnode
author: Wallace Espindola
subtitle: "A build log in plain Java 25: record pairing, implied decimals, a tag that keeps going and an amount that hides in nested XML"
description: "Building CODA, MT940 and camt.053 parsers in JDK-only Java 25: the dead ends, how the code handles them and the tests that pin each fix."
tags: [java, fintech, iso20022, parsing, testing]
---

![Aurora ribbon of light flowing across a dark background with the words Build log](banner.png)

# What three bank statement parsers taught me about CODA, MT940 and camt.053

Wallace Espindola, Solution Architect · [GitHub](https://github.com/wallaceespindola/) · [LinkedIn](https://www.linkedin.com/in/wallaceespindola/)

**TL;DR:** Building JDK-only parsers for CODA, MT940 and camt.053 hit traps in every format: paired CODA records and implied decimals, an MT940 tag that keeps going and a misleading date, and a camt.053 amount repeated deeper in the XML. An equality test across the three formats catches most of them, and the rest need their own tests.

I gave myself a small goal for the [demystify-banking-formats](https://github.com/wallaceespindola/demystify-banking-formats) repo: take one bank day for one account, written out three times (as a Belgian CODA file, as an MT940 message and as a camt.053 XML statement), and parse all three into the same Java object. One `Statement` record, three parsers, JDK only, Java 25. If the three results weren't equal, one of the parsers was wrong.

That last sentence is the useful part. Each format has a spot where the obvious first reading is wrong, and a parser written from that reading still compiles and often passes on the sample.

This is the build log: the dead ends, what the current code does about them and which test in `examples/src/test` keeps each fix in place. It isn't a tour of the formats or of ISO 20022 (the repository's front page covers the map). The files in `docs/samples` are trimmed teaching samples, not production messages, and the parsers read only the fields the model needs.

## The rule I set before writing any parser

The data is small on purpose: ACME NV's account `BE68539007547034` opens at 1,000.00 EUR, receives 250.00 EUR from DUPONT SA with the Belgian structured reference `+++123/4567/89002+++` and closes at 1,250.00 EUR. Every format has to produce exactly that, down to the scale of each `BigDecimal`.

So the last thing `Main` does with the statements is this line:

```java
        System.out.println("Same statement in all three formats: " + (coda.equals(mt940) && mt940.equals(camt)));
```

Record equality does the comparing. That's convenient, and it's strict: a counterparty of `null` instead of `"DUPONT SA"`, a booking date one day off or an amount of `250.000` instead of `250.00` all make it print `false`. Most of what follows is about getting past that strictness.

## CODA: the movement that arrives in pieces

CODA is fixed-width text from Febelfin: 128 characters per line, the record type in column 1 and, for movements, a part number in column 2. The sample's one movement takes two lines, a record 21 and a record 23:

```text
21000100000000000000000000000000000000000250000241126001500001101123456789002                                      24112600100 1
2300010000BE71096123456769                     DUPONT SA                                                                     0 0
```

The 21 carries the sign, the amount, the structured reference and the entry date. The 23 carries the counterparty's account and name. A 22 can sit between them with the BIC and purpose codes.

The natural first version reads each line as a self-contained thing and maps one record to one result. That's how most line-based parsers are written, and it's wrong for CODA, because a movement is spread over records that only make sense together. You end up either with an entry that has no counterparty or with a counterparty that belongs to nothing.

The fix is a small state machine: hold the movement from the 21 as "pending" and finish it when its partner shows up. Here are the three movement cases and the new-balance case, trimmed from the `switch` in `CodaParser`:

```java
                case "21" -> {                                 // movement, part 1
                    if (pending != null) {
                        entries.add(pending.toEntry(null));    // previous movement had no part 3
                    }
                    pending = new Movement(
                            amount(line.charAt(31), cut(line, 33, 47)),  // sign in 32
                            date(cut(line, 116, 121)),                    // entry date
                            structuredReference(line));
                }
                case "22" -> { }                               // movement, part 2: BIC, purpose codes
                case "23" -> {                                 // movement, part 3: counterparty
                    if (pending == null) {
                        throw new IllegalArgumentException("CODA record 23 without a preceding 21");
                    }
                    String counterparty = cut(line, 48, 82).strip();
                    entries.add(pending.toEntry(counterparty));
                    pending = null;
                }
                case String r when r.startsWith("8") -> {     // new balance
                    if (pending != null) {
                        entries.add(pending.toEntry(null));
                        pending = null;
                    }
                    closing = amount(line.charAt(41), cut(line, 43, 57)); // sign in 42
                    closingDate = date(cut(line, 58, 63));
                }
```

Three rules come out of it. A part 3 is optional, so a new 21 flushes the pending movement without a counterparty before starting the next one. A record 8 (the new balance) flushes it too, since no movement can follow the closing balance. And a 23 with nothing pending is a broken file, so it throws instead of guessing which movement it belongs to.

![Flowchart of how CodaParser handles each line: a line that is not 128 characters throws; record 1 reads the opening balance; record 21 first adds any pending movement without a counterparty, then starts a new pending movement; record 23 throws when nothing is pending, otherwise adds the entry with its counterparty; record 8 adds any pending movement and reads the closing balance; records 0, 22, 3x, 4 and 9 are skipped](diagrams/coda-pairing.png)

The throwing rule is the one a test pins down. A 23 on its own, padded to 128 characters, has to fail:

```java
    @Test
    void codaRejectsPart3WithoutPart1() {
        String part3 = "%-128s".formatted("2300010000");
        assertThrows(IllegalArgumentException.class, () -> new CodaParser().parse(List.of(part3)));
    }
```

The happy path is pinned by `codaReadsTheStatement`, which compares the parsed sample with the expected statement, counterparty included. Two paths in the diagram have no test yet: the flush on a second 21 and the flush on record 8 both need a movement without a part 3, and the sample doesn't have one. The code also has a gap I left on purpose, which the diagram doesn't draw: if the lines run out while a movement is pending, the loop ends and that movement is dropped. A well-formed file closes with a record 8 before the trailer, so the sample never gets there, but a truncated file would lose its last movement silently. A flush after the loop (or an exception) would be the right fix.

## Three implied decimals, and a scale that won't round

The amount in the 21 above is `000000000250000`. CODA amounts are 15 digits with three implied decimals, so that's 250.000, and the sign sits in its own position (`0` credit, `1` debit). The other two formats say 250,00 and 250.00.

The decimal point is easy. What bites is `equals`, because `BigDecimal.equals` compares scale as well as value, and `250.000` is not equal to `250.00`. I wanted every parser to produce scale 2 and I didn't want to round anything to get there. Here's the method:

```java
    /** CODA amounts: 15 digits, 3 implied decimals; sign 0 = credit, 1 = debit. A non-zero third decimal fails fast. */
    private static BigDecimal amount(char sign, String digits) {
        BigDecimal value = new BigDecimal(digits).movePointLeft(3).setScale(2);
        return sign == '1' ? value.negate() : value;
    }
```

`setScale(2)` without a rounding mode is a deliberate choice. When the third decimal is zero it just drops it. When it isn't, `BigDecimal` throws `ArithmeticException`, because it would have to round and nobody told it how. For a bank statement I'd rather stop the import than quietly change a balance by a fraction of a cent, so the method fails fast and the Javadoc says so.

The test for this method covers the sign, using an old-balance record built inline. A sign of `1` in position 43 and `500000` in the amount must come back as -500.00:

```java
    @Test
    void codaReadsDebitSign() {
        // record 1, IBAN structure, sign 1 (debit) in position 43, 500.000 with 3 implied decimals
        String oldBalance = "%-128s".formatted(
                "12001" + "%-34s".formatted("BE68539007547034") + "EUR" + "1" + "000000000500000" + "231126");
        Statement s = new CodaParser().parse(List.of(oldBalance));
        assertEquals(new BigDecimal("-500.00"), s.openingBalance());
    }
```

Note the expected value is `new BigDecimal("-500.00")`, with two decimals. If `setScale(2)` went missing, this assertion would fail on scale alone. No test feeds a non-zero third decimal yet, so the fail-fast behaviour rests on the `BigDecimal` contract rather than on a test in this repo. That's on my list.

## Counting from one, the way the PDF does

The Febelfin specification describes every field as a 1-based, inclusive range: the IBAN in 6 to 39, the currency in 40 to 42 and so on. Java's `substring` is 0-based with an exclusive end. Translating every range by hand is where off-by-one bugs come from, and in a fixed-width format an off-by-one doesn't fail. It reads the neighbouring field's first character and carries on.

So I stopped translating and wrote a helper that takes the spec's numbers as they are printed:

```java
    /** Substring by 1-based, inclusive positions, the way the spec writes them. */
    private static String cut(String line, int from, int to) {
        return line.substring(from - 1, to);
    }
```

Now `cut(line, 48, 82)` for the counterparty name can be checked against the PDF without any arithmetic. The single-character reads are the exception: `line.charAt(31)` is "sign in 32", and each one carries that comment so the 0-based index doesn't look like a typo.

The other guard is cheaper still. Every line must be exactly 128 characters, checked before the `switch`, and `codaRejectsLinesThatAreNot128Characters` feeds it `"0000"` and expects an `IllegalArgumentException`. A file that went through an editor that trims trailing spaces fails on the first line instead of producing shifted fields.

![Close-up of a monitor showing syntax-highlighted source code in a dark editor theme](images/java-monitor.jpg)

*Photo by [Ilya Pavlov](https://unsplash.com/@ilyapavlov) on [Unsplash](https://unsplash.com/photos/OqtafYT5kTw)*

## MT940: the tag that keeps going

MT940 swaps positions for tags. Each field starts with `:NN:` or `:NNa:` at the beginning of a line, and you'd think splitting on that pattern is the whole job. It nearly is, except for `:86:`, the free-text information to the account owner. It can run over several lines, and the continuation lines have no tag at all.

Skipping untagged lines is the tempting shortcut. It works on the sample, because the sample keeps `:86:` on one line, but on a statement where the bank wraps the name and the reference onto separate lines, the reference vanishes. The fix is to remember the last tag seen and append untagged lines to `:86:` when that's what came before. Here's the loop from `Mt940Parser.parse`:

```java
        String lastTag = null;
        for (String line : lines) {
            Matcher tag = TAG.matcher(line);
            if (!tag.matches()) {
                if (line.startsWith("{") || line.startsWith("-}")) {
                    continue; // {1:}{2:}{4: block wrappers and the closing -}
                }
                if ("86".equals(lastTag) && !statementLines.isEmpty()) {
                    statementLines.getLast()[1] += " " + line.strip(); // :86: continues on up to 6 lines
                }
                continue;
            }
            lastTag = tag.group(1);
            switch (lastTag) {
                case "61" -> statementLines.add(new String[] {tag.group(2), ""});
                case "86" -> {
                    if (!statementLines.isEmpty()) {
                        statementLines.getLast()[1] = tag.group(2);
                    } // a :86: before any :61: describes the whole statement; not needed here
                }
                default -> header.put(lastTag, tag.group(2));
            }
        }
```

There's a second trap in the same field. A `:86:` normally follows a `:61:` statement line and describes that movement, but a `:86:` that appears before the first `:61:` describes the statement as a whole. Code that attaches every `:86:` to the last entry either has no entry to attach it to yet or, once it tracks one loosely, pins statement text onto a movement. The `!statementLines.isEmpty()` checks make both the tagged line and its continuations go nowhere until a `:61:` exists.

One test covers both traps, plus the date problem in the next section. It has a statement-level `:86:` before the movement and a movement `:86:` that wraps onto a second line:

```java
    @Test
    void mt940JoinsMultiLineField86AndSkipsStatementLevelInfo() {
        Statement s = new Mt940Parser().parse(List.of(
                ":20:STMT-20261124",
                ":25:BE68539007547034",
                ":60F:C261123EUR1000,00",
                ":86:STATEMENT LEVEL INFORMATION",
                ":61:2611251124CR250,00NTRFNONREF",
                ":86:DUPONT SA",
                "+++123/4567/89002+++",
                ":62F:C261124EUR1250,00"));
        Statement.Entry entry = s.entries().getFirst();
        assertEquals("DUPONT SA", entry.counterparty());
        assertEquals("123456789002", entry.reference());
        assertEquals(LocalDate.of(2026, 11, 24), entry.bookingDate()); // entry date, not value date 25 Nov
    }
```

If the continuation line were dropped, the reference would be `null`. If the statement-level line leaked in, the counterparty would contain `STATEMENT LEVEL INFORMATION`. The reference comes out as digits only because the parser pulls the `+++123/4567/89002+++` pattern out of the text and joins its groups, which is how it ends up equal to the CODA reference.

## The date in :61: that isn't the booking date

The `:61:` line packs a lot into one string with no separators. This is the pattern the parser uses, verbatim:

```java
    private static final Pattern LINE_61 = Pattern.compile("(\\d{2})(\\d{4})(\\d{4})?(R?[CD])([A-Z])?([\\d,]+).*");
```

Read left to right: the year and the month-day of the value date (`yyMMdd`), an optional entry date as month-day only, the debit/credit mark, an optional funds code letter, then the amount with a decimal comma. In the test line `2611251124CR250,00`, that's value date 25 November 2026, entry date 24 November, mark `C` and funds code `R`.

Two details there are easy to get wrong. First, `CR` isn't "credit reversal". The mark is `C`, and the `R` is the funds code (the last letter of `EUR`). A reversal is written `RC` or `RD`, with the `R` in front, which is why the group is `R?[CD]`. Second, the value date is the first thing on the line, so it's the easy date to grab. CODA's 21 and camt.053's `BookgDt` both give the entry date, and in the sample the two dates match, so a parser that reads the value date as the booking date would still pass the equality check. The test above moves the value date to the 25th to break that coincidence.

The `entry` method builds the booking date from the year of the value date plus the entry date when there is one:

```java
    private static Statement.Entry entry(String[] pair) {
        Matcher m = LINE_61.matcher(pair[0]);
        if (!m.matches()) {
            throw new IllegalArgumentException("Unreadable :61: line: " + pair[0]);
        }
        String info = pair[1];
        Matcher ogm = OGM.matcher(info);
        String reference = ogm.find() ? ogm.group(1) + ogm.group(2) + ogm.group(3) : null;
        String counterparty = ogm.reset().replaceAll("").strip();
        // :61: starts with the value date (YYMMDD), then an optional entry date (MMDD): the booking date
        String bookingDate = m.group(3) != null ? m.group(1) + m.group(3) : m.group(1) + m.group(2);
        return new Statement.Entry(
                LocalDate.parse(bookingDate, YYMMDD), signed(m.group(4), m.group(6)), counterparty, reference);
    }
```

Borrowing the year has a known edge: a movement booked on 31 December with a value date in early January would get the January year. The code doesn't handle that and no test covers it. The counterparty rule has a bigger caveat, which the class Javadoc states: `:86:` is free text, and "name, then structured reference" is one bank's dialect, not a standard.

## camt.053: the amount you get depends on how you search

After two text formats, XML felt like the easy one. Every value has a named element, so there's nothing to count and no tag to carry over. The parser uses the JDK's DOM API, and the top of `parse` sets it up and walks the entries:

```java
        DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();
        factory.setNamespaceAware(true);
        factory.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true); // no XXE
        Document doc = factory.newDocumentBuilder().parse(xml);
        Element stmt = first(doc.getDocumentElement(), "Stmt");

        Element opening = balance(stmt, "OPBD");
        Element closing = balance(stmt, "CLBD");
        List<Statement.Entry> entries = new ArrayList<>();
        for (Element ntry : children(stmt, "Ntry")) {
            BigDecimal amount = signed(ntry);
            String counterparty = amount.signum() < 0 ? "Cdtr" : "Dbtr"; // the other side of the entry
            entries.add(new Statement.Entry(
                    LocalDate.parse(text(first(ntry, "BookgDt"), "Dt")),
                    amount,
                    text(first(ntry, counterparty), "Nm"),
                    text(first(ntry, "CdtrRefInf"), "Ref")));
        }
```

The trap here is the search itself. `first` uses `getElementsByTagNameNS("*", localName)`, which searches every descendant, and that's fine for elements that occur once under an entry, like `BookgDt`. Using it for the amount and the credit/debit indicator too is the easy mistake. That's a problem in camt.053, because an entry can hold transaction details below it that repeat amounts for the individual transactions, and a descendant search returns whichever `Amt` comes first in document order. On the sample it works, which is exactly why it's dangerous: the sample's `TxDtls` has no amount, so no test would notice.

So the amount and sign come only from direct children of the entry (or of the balance):

```java
    /** Amount and sign are direct children of Bal and Ntry; transaction details below repeat them. */
    private static BigDecimal signed(Element amountOwner) {
        BigDecimal value = new BigDecimal(children(amountOwner, "Amt").getFirst().getTextContent().strip())
                .setScale(2);
        String indicator = children(amountOwner, "CdtDbtInd").getFirst().getTextContent().strip();
        return "DBIT".equals(indicator) ? value.negate() : value;
    }
```

The `setScale(2)` shows up again, and for the same reason as in CODA. The XML says `250.00` today, but nothing stops a bank from sending `250` and breaking `equals` on scale.

The counterparty is the next dead end. In camt.053 the related parties are named by role: `Dbtr` is whoever paid, `Cdtr` is whoever got paid. Reading `Cdtr` for the counterparty sounds reasonable until you notice that on a credit to your own account, the creditor is you. The counterparty is the other side, so the code picks `Dbtr` for a credit and `Cdtr` for a debit, based on the sign it already computed. The sample is a credit, so `camt053ReadsTheStatement` covers the `Dbtr` branch. There's no debit entry in the camt.053 sample, which leaves the `Cdtr` branch without a test.

Two lines in the setup deserve a sentence each. The `"*"` namespace wildcard means the parser matches on local names and ignores the version in the namespace (the sample uses `camt.053.001.08`), so a bank on another version goes through the same code as long as the elements it reads keep their names. And `disallow-doctype-decl` rejects any document with a `DOCTYPE`, which shuts out XML external entity (XXE) tricks. ISO 20022 messages don't use a DTD, so a statement that arrives with one is suspicious anyway, and there's nothing to lose by refusing it.

## The one test that ties it together

Each parser has its own test against the sample, and they all compare with the same constant:

```java
    private static final Statement EXPECTED = new Statement(
            "BE68539007547034", "EUR",
            new BigDecimal("1000.00"), LocalDate.of(2026, 11, 23),
            new BigDecimal("1250.00"), LocalDate.of(2026, 11, 24),
            List.of(new Statement.Entry(LocalDate.of(2026, 11, 24), new BigDecimal("250.00"), "DUPONT SA", "123456789002")));
```

This constant catches most of the dead ends above. The pending-movement mistake in CODA leaves the counterparty `null`. A missing `setScale(2)` changes `1000.00` to `1000.000`. A reference that still has its slashes (`123/4567/89002`) doesn't match `123456789002`. The value-date and descendant-search mistakes pass on the sample, which is why the MT940 test moves the value date and why the camt.053 fix rests on the code, not on this constant.

`make run` does the same comparison outside the tests, on the files in `docs/samples`. After printing the three statements, the last line of that part of the output is:

```text
Same statement in all three formats: true
```

## What I'd still change

The repo is a teaching example, and some of its edges are visible in this log. Here's what I'd fix before anyone pointed it at real files:

- **CODA end of input:** flush or reject a movement that is still pending when the lines run out, and add tests for the flush on a second 21 and on record 8.
- **Sub-cent amounts:** a test that feeds a non-zero third decimal and expects the `ArithmeticException`, so the fail-fast rule is pinned and not only documented.
- **MT940 year boundary:** derive the entry date's year properly when the value date is in the next or previous year.
- **MT940 dialects:** the `:86:` rules belong behind a per-bank strategy, since every bank writes that field its own way.
- **camt.053 debits:** a debit entry in a test, so the `Cdtr` branch is covered.

None of these change the approach, since they're all cases the single sample day doesn't reach.

## Wrapping up

CODA splits a movement across records, so the parser has to hold state and pair them. MT940 hides its trouble in a free-text field that wraps and in a line that starts with the wrong date. camt.053 looks self-describing, until a descendant search returns an amount from the wrong level and the creditor turns out to be you. The rule I set at the start, that the three results must be equal (scale included), caught most of it, and the cases it can't reach are listed above.

Which of these three formats has given you the strangest bug, and was it the format or one bank's version of it? I'd like to hear in the comments.

**Examples repository:** every example in this article (the CODA, MT940 and camt.053 samples, `CodaParser`, `Mt940Parser`, `Camt053Parser`, `Main`, `StatementParsersTest` and the `make run` output) is in <https://github.com/wallaceespindola/demystify-banking-formats>.

Need more tech insights?<br>
Check out my GitHub, LinkedIn, and Speaker Deck.<br>
Happy coding!

Wallace Espindola, Solution Architect

- GitHub: <https://github.com/wallaceespindola/>
- LinkedIn: <https://www.linkedin.com/in/wallaceespindola/>
- Speaker Deck: <https://speakerdeck.com/wallacese>
