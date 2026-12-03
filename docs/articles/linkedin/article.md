---
author: Wallace Espindola
email: wallace.espindola@gmail.com
linkedin: https://www.linkedin.com/in/wallaceespindola/
github: https://github.com/wallaceespindola/
description: A practical comparison of pain, pacs, camt, MT, CODA and PSD2 APIs. What each banking format is good for, where it falls short and which one to pick for the job.
---

# Bank formats compared: what each one is good for

![Abstract banner with light ribbons converging into one bright knot and the words One stack](banner.png)

A treasury project kicks off and the first integration call sounds like this: the ERP exports pain.001, one bank returns MT940, the Belgian bank offers CODA or camt.053, and someone asks whether PSD2 would replace all of it. Those formats don't all do the same job, so comparing them in one list doesn't get you far.

The useful comparison starts with the job. Who is sending the data, who is reading it and what do they need to do with it? Once that's clear, there are usually only one or two candidates left, and you can compare them on what they keep, what they lose and how hard they are to read.

This article goes through the formats that way, with their strengths and limits. The sample files and the small Java utilities behind the comparison are in [demystify-banking-formats on GitHub](https://github.com/wallaceespindola/demystify-banking-formats).

## Start from the job

Five jobs cover most of what a company or a bank does with these files. The middle column is the current answer. The right column is what it replaces, although banks still deliver several of those statement files:

![Formats by job: a company asks its bank to pay with pain.001, answered by pain.002; a bank pays another bank with pacs.008, called MX on Swift, which replaces MT103; a bank reports during the day with camt.052 and camt.054, which replace MT942, MT900 and MT910; a bank sends the daily statement with camt.053, which replaces MT940, CODA, CFONB 120, Norma 43 and CBI RH; a licensed app reads an account through a PSD2 account API, JSON over HTTPS](diagrams/format-by-job.png)

ISO 20022 isn't a box in that picture because it's the standard behind three of the names. pain, pacs and camt are its message families. CBPR+ and CGI-MP aren't boxes either: they are rulebooks that narrow the same messages, CBPR+ for cross-border traffic between banks and CGI-MP for files between companies and banks.

## Payment formats side by side

**pain.001, the payment order**

- **Good for:** sending a batch of payments from an ERP to a bank. One file can hold several batches, each with its own debtor account and execution date, plus a control sum the bank can check.
- **Watch out for:** bank dialects. CGI-MP aims at one file for all your banks, but banks still publish their own guides on top, so test with each one.

**pacs.008, the interbank transfer**

- **Good for:** carrying the full payment between banks. Names, structured addresses and remittance details have their own fields, and the UETR tracks the payment along the chain.
- **Watch out for:** schema validation that passes while the network still says no. The CBPR+ rules are stricter than the base XSD.

**MT103, the predecessor**

- **Good for:** reading archives and feeding older internal systems that still expect it. It's compact and people who know the tags can read it by eye.
- **Watch out for:** lines of 35 characters and free-text addresses. Swift [ended the MT and ISO 20022 coexistence for cross-border payment instructions on 22 November 2025](https://www.swift.com/insights/news/iso-20022-bytes-payments-journey-continues), so I wouldn't build anything new on it for that traffic.

The difference shows when you convert. The repo has a small translator from pacs.008 to MT103 that reports what didn't fit. Two lines of its output:

```text
  - :59: name truncated, lost "ldings LLC"
  - :59: street truncated, lost "0"
```

That lost zero turns building 1200 into building 120. The translator reports the loss, but whoever receives the MT103 just sees an ordinary address.

## Statement formats side by side

This is where most companies have a real choice, because many banks can deliver the same statement in more than one format. Here is the reference of one 250.00 EUR credit as CODA (start of the line only), MT940 and camt.053 write it:

```text
21000100000000000000000000000000000000000250000241126001500001101123456789002
:86:DUPONT SA +++123/4567/89002+++
<Ref>123456789002</Ref>
```

**CODA, the Belgian statement**

- **Good for:** Belgian accounting packages and ERPs that already import it. Every line has 128 characters, every position is defined in the [Febelfin specification](https://febelfin.be/media/pages/publicaties/2023/febelfin-standaarden-voor-online-bankieren/5d601609cd-1754302976/standard-coda-2.7-en.pdf) and the structured reference has a fixed place.
- **Watch out for:** it's a national format. A group with accounts in France, Spain or Italy meets CFONB 120, Norma 43 or CBI RH there, each with its own layout.

**MT940, the Swift statement**

- **Good for:** reach. ERPs and treasury tools have imported it for years, and balances and amounts are easy to extract.
- **Watch out for:** the `:86:` field. It's free text and each bank fills it in its own way, so the counterparty and the reference need rules per bank.

**camt.053, the ISO 20022 statement**

- **Good for:** automatic reconciliation. Counterparty, structured reference and end-to-end reference have named elements, so when the bank fills them in, the matching code doesn't have to guess.
- **Watch out for:** size and versions. The files are much longer than the other two, and banks don't all send the same version of the message.

![Whiteboard with orange and blue sticky notes arranged in columns](images/whiteboard-notes.jpg)

*Photo by [Paymo](https://unsplash.com/@paymo) on [Unsplash](https://unsplash.com/photos/JXyY3jRV9oI)*

## Where PSD2 fits

PSD2 is [Directive (EU) 2015/2366](https://eur-lex.europa.eu/eli/dir/2015/2366/oj), so it's law, not a file. It made banks give licensed third parties access to payment accounts, and API standards such as Berlin Group NextGenPSD2 and STET define the calls.

- **Good for:** apps that read balances and transactions on demand, or start a payment, with the customer's consent.
- **Watch out for:** treating it as a replacement for the statement file. Access depends on a license and on consent, and bookkeeping usually wants a complete, closed statement per day.

## Which one I'd pick

1. **Paying suppliers from an ERP:** pain.001, following CGI-MP where the bank supports it. Import the pain.002 too, or rejected payments stay invisible until someone calls.
2. **New statement import:** camt.053, when the bank offers it.
3. **Existing CODA or MT940 import that works:** keep it, and ask for camt.053 in parallel before you change anything.
4. **Cash position during the day:** camt.052 for the account report, camt.054 for single debits and credits.
5. **Letting your app read customers' accounts at their banks:** a PSD2 API, with the licensing question answered first.

These are my defaults, not rules. Your bank's actual offer and what your ERP can import will overrule some of them.

## Small utilities to compare them yourself

The repo lets you try this on sample files you can open and edit:

- **Sample files:** the same story as pain.001, pacs.008, CODA, MT940 and camt.053, trimmed for teaching.
- **Three statement parsers:** `CodaParser`, `Mt940Parser` and `Camt053Parser`, plain Java 25 without libraries, all returning the same `Statement` record.
- **A loss reporter:** `Pacs008ToMt103` builds the MT103 and lists what was cut or flattened.
- **A glossary:** every acronym in the repo, with how it's used there.

Run `make run` and the statement part ends with this line:

```text
Same statement in all three formats: true
```

The three files look very different, but the parsers return equal `Statement` records. The parsers are teaching code, so treat them as a way to understand the formats and not as a library for production.

## Wrapping up

Compare formats that do the same job: pacs.008 with MT103, camt.053 with CODA and MT940. ISO 20022 messages keep more data and cost more to parse. The older formats are compact and well supported where they're used, and they pay for it in free text or fixed space. PSD2 APIs sit next to them as a way to access accounts.

Which formats does your team exchange with its banks today, and which one gives you the most trouble? Let me know your thoughts in the comments.

---

**Examples repository:** every example in this article (the payment and statement samples, the three Java parsers, the MT103 loss report and the diagram) is in <https://github.com/wallaceespindola/demystify-banking-formats>.

Need more tech insights?
Check out my GitHub, LinkedIn, and Speaker Deck.
Happy coding!

Wallace Espindola, Solution Architect

GitHub: <https://github.com/wallaceespindola/>
LinkedIn: <https://www.linkedin.com/in/wallaceespindola/>
Speaker Deck: <https://speakerdeck.com/wallacese>
Email: <wallace.espindola@gmail.com>

**#iso20022 #payments #banking #fintech #softwarearchitecture**
