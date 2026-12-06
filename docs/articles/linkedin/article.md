---
author: Wallace Espindola
email: wallace.espindola@gmail.com
linkedin: https://www.linkedin.com/in/wallaceespindola/
github: https://github.com/wallaceespindola
description: pain, pacs, camt, MT, CODA and PSD2 APIs compared as integration contracts, by data capacity, identifiers, validation, versioning and place in the architecture.
---

# Bank formats compared: a solution architect's view

![Abstract banner with light ribbons converging into one bright knot and the words Formats as contracts](banner.png)

**TL;DR:** Compare bank formats as integration contracts: what data each carries, which identifiers survive, how it's validated and how it changes. ISO 20022 messages carry the most data, CODA and MT940 still work behind an adapter, and PSD2 APIs are a different integration style.

A typical bank integration puts several formats on one diagram: the ERP exports pain.001, one bank returns MT940, the Belgian bank offers CODA or camt.053, and there's a PSD2 API for account data. As a solution architect I look at each of them as an integration contract. What data can it carry, which identifiers survive, how do I validate it and where does it enter the system?

This article compares the formats on those points, with short extracts from the repo's sample files, and ends with the choices I'd make. Those samples and the Java 25 code behind them are in [demystify-banking-formats on GitHub](https://github.com/wallaceespindola/demystify-banking-formats).

## Compare contracts that do the same job

The first mistake is to compare across jobs. These are the five interactions I'd put on the context diagram, with the current format in the middle and the one it replaces on the right (banks still deliver several of the older statement files):

![Formats by job: a company asks its bank to pay with pain.001, answered by pain.002; a bank pays another bank with pacs.008, called MX on Swift, which replaces MT103; a bank reports during the day with camt.052 and camt.054, which replace MT942, MT900 and MT910; a bank sends the daily statement with camt.053, which replaces MT940, CODA, CFONB 120, Norma 43 and CBI RH; a licensed app reads an account through a PSD2 account API, JSON over HTTPS](diagrams/format-by-job.png)

ISO 20022 is the model behind pain, pacs and camt. CBPR+ (cross-border, bank to bank) and CGI-MP (corporate to bank) are usage rules on top of the same messages, so they belong in your validation design and not in the list of formats.

## Statement formats: position, tag or element

Here is the same 250.00 EUR credit from DUPONT SA in three contracts, trimmed from the samples.

**CODA** uses the position in a 128-character line (both lines are cut here; record 21 continues with the entry date in positions 116 to 121):

```text
21000100000000000000000000000000000000000250000241126001500001101123456789002
2300010000BE71096123456769                     DUPONT SA
```

Record 21 holds the amount in positions 33 to 47 (15 digits, three implied decimals) and the structured reference in 66 to 77, after the type code `101`. Record 23 adds the counterparty, so the parser keeps state between lines. The [Febelfin specification](https://febelfin.be/media/pages/publicaties/2023/febelfin-standaarden-voor-online-bankieren/5d601609cd-1754302976/standard-coda-2.7-en.pdf) defines every position. It's deterministic, but Belgian only.

**MT940** uses tags:

```text
:60F:C261123EUR1000,00
:61:2611241124CR250,00NTRFNONREF//0000000000000001
:86:DUPONT SA +++123/4567/89002+++
:62F:C261124EUR1250,00
```

`:60F:` opens the statement and `:62F:` closes it. `:61:` packs value date, entry date, credit mark (`C`), funds code (`R`, from EUR), amount, type and two short references. The counterparty and the structured reference sit in `:86:`, which is free text, so the real contract is the format plus one bank's dialect. Plan one rule set per bank.

**camt.053** uses elements:

```xml
<Ntry>
  <Amt Ccy="EUR">250.00</Amt>
  <CdtDbtInd>CRDT</CdtDbtInd>
  ...
  <BookgDt><Dt>2026-11-24</Dt></BookgDt>
  ...
  <NtryDtls>
    <TxDtls>
      <Refs><EndToEndId>INV-2026-001</EndToEndId></Refs>
      <RltdPties>
        <Dbtr><Pty><Nm>DUPONT SA</Nm></Pty></Dbtr>
      </RltdPties>
      <RmtInf>
        <Strd>
          <CdtrRefInf>
            <Ref>123456789002</Ref>
          </CdtrRefInf>
        </Strd>
      </RmtInf>
    </TxDtls>
  </NtryDtls>
</Ntry>
```

Status, value date, transaction code, debtor account and reference type are left out here, but each has its own element too. The parser is generic across banks as long as they fill those elements, and the price is larger files and several message versions in use. camt.052 and camt.054 use the same kind of `Ntry` for intraday reports and notifications.

If I can choose, I take camt.053. Larger files and version handling are problems I can solve once for all banks, which isn't true of `:86:` rules or a national record layout.

## Payment formats: what survives the conversion

**pain.001** is the order from the ERP, with three levels (trimmed):

```xml
<GrpHdr>
  <MsgId>ACME-20261124-01</MsgId>
  <CtrlSum>12500.00</CtrlSum>
</GrpHdr>
<PmtInf>
  <PmtInfId>BATCH-01</PmtInfId>
  <ReqdExctnDt><Dt>2026-11-24</Dt></ReqdExctnDt>
  <DbtrAcct><Id><IBAN>BE68539007547034</IBAN></Id></DbtrAcct>
  <CdtTrfTxInf>
    <PmtId><EndToEndId>INV-2026-0042</EndToEndId></PmtId>
    <Amt><InstdAmt Ccy="USD">12500.00</InstdAmt></Amt>
  </CdtTrfTxInf>
</PmtInf>
```

`GrpHdr` is the file, `PmtInf` the batch (one debtor account and execution date) and `CdtTrfTxInf` the transfer. Control sums can appear on the file and the batch (the sample has only the first), while pain.002 can report a status for the file, a batch or a single transfer, so your internal payment model needs all three levels.

**pacs.008** carries the transfer between banks. This is the content of its `Cdtr` element (the account is next to it, in `CdtrAcct`):

```xml
<Nm>Globex Corporation International Holdings LLC</Nm>
<PstlAdr>
  <StrtNm>North Industrial Park Boulevard</StrtNm>
  <BldgNb>1200</BldgNb>
  <PstCd>62701</PstCd>
  <TwnNm>Springfield</TwnNm>
  <CtrySubDvsn>IL</CtrySubDvsn>
  <Ctry>US</Ctry>
</PstlAdr>
```

**MT103** has lines of 35 characters and a limited character set. The same creditor, translated by the repo's `Pacs008ToMt103`:

```text
:59:/123456789
Globex Corporation International Ho
North Industrial Park Boulevard 120
62701 Springfield IL US
```

That capacity gap is an architecture concern wherever an internal system still expects MT. The translator reports it as data (three of the five lines):

```text
  - :59: name truncated, lost "ldings LLC"
  - :59: street truncated, lost "0"
  - EndToEndId INV-2026-0042 has no MT103 field (kept only if the bank maps it to :70:)
```

This translator gives the name, street and town one line each, so the lost zero turns building 1200 into 120 and nothing in its MT103 shows the cut. Other translation rules split or mark text differently, but the space is still limited. So if a translation has to stay, make it return its losses and decide who handles them. Swift [ended the MT and ISO 20022 coexistence for cross-border payment instructions on 22 November 2025](https://www.swift.com/insights/news/iso-20022-bytes-payments-journey-continues), and I wouldn't design anything new around MT103 for that traffic.

![Whiteboard with orange and blue sticky notes arranged in columns](images/whiteboard-notes.jpg)

*Photo by [Paymo](https://unsplash.com/@paymo) on [Unsplash](https://unsplash.com/photos/JXyY3jRV9oI)*

## Identifiers are the correlation keys

Reconciliation, tracing and duplicate detection all depend on picking the right key:

- **MsgId:** identifies one message or file between two parties. I'd use it, with the sender, to reject a file that arrives twice.
- **InstrId:** a reference between two adjacent parties. In the sample conversion it ends up in `:20:`.
- **EndToEndId:** set by the paying customer and meant to reach the statement. I'd match my own outgoing payments on it. For incoming credits the payer chose the value, so I'd match on the structured reference first.
- **UETR:** a UUID that follows a Swift payment across the chain. In an MT103 it sits in the user header (block 3, field 121), so it survives where EndToEndId has no field.

Store all four as separate columns. Merging them into one "reference" field is hard to undo later.

## Validation is three gates

1. **Syntax:** the XSD for ISO 20022, line length and record order for CODA, tag patterns for MT.
2. **Usage rules:** CBPR+, CGI-MP and the bank's own guide. Schema-valid messages get rejected at this gate.
3. **Business checks:** control sums on payments, and opening balance plus entries equals closing balance on statements.

Keep the second gate configurable per bank and version, because it changes on someone else's calendar. And treat every file as untrusted input. The repo's XML parser rejects DOCTYPE declarations, which closes XXE:

```java
factory.setNamespaceAware(true);
factory.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true); // no XXE
```

It also matches elements by local name, so a new camt.053 version doesn't break it by itself. The trade-off is that a changed structure can slip through as empty fields. In production I'd check the namespace against the versions I've tested, pick the XSD from it and hold anything unknown.

## PSD2 is a different integration style

PSD2 is [a directive](https://eur-lex.europa.eu/eli/dir/2015/2366/oj), and it covers payment initiation as well as account data. The contract is each bank's implementation of an API standard such as Berlin Group NextGenPSD2 or STET: JSON over HTTPS, with field names borrowed from ISO 20022. Architecturally it's request and response with consent, certificates and strong customer authentication, while statements are batch files that close a day.

The pain.001 payment above, as a Berlin Group style response could show it (trimmed, from the repo's research notes rather than the statement samples):

```json
"endToEndId": "INV-2026-0042",
"bookingDate": "2026-11-24",
"transactionAmount": { "currency": "USD", "amount": "-12500.00" },
"creditorName": "GLOBEX CORP",
"remittanceInformationUnstructured": "INV-2026-0042"
```

The creditor name is shorter than in the pain.001, so match on `endToEndId`, not on names.

Access is for licensed providers, so an ERP normally goes through one. I'd use the API for on-demand account data and keep the statement as the record for bookkeeping.

## The choices I'd make

- **ERP to bank:** pain.001 with the CGI-MP profile, and pain.002 processed as part of the same flow.
- **New statement feed:** camt.053. **Intraday:** camt.052 for the account report, camt.054 for single entries.
- **Working CODA or MT940 feed:** leave it, put it behind an adapter and ask for camt.053 in parallel.
- **Internal model:** names and structure close to ISO 20022, one adapter per format, no bank format past the edge.

The repo has small utilities to test that last point: `CodaParser`, `Mt940Parser` and `Camt053Parser` map to one `Statement` record, and `Pacs008ToMt103` lists what MT drops. `make run` compares the three statements:

```text
Same statement in all three formats: true
```

## Where this comparison stops

The samples are trimmed and the parsers are teaching code: one statement per file, one `:86:` dialect, DOM instead of streaming. `Pacs008ToMt103` is a teaching example too, not a CBPR+ translator. The parsers don't run the three validation gates, and `Statement` keeps only the structured reference, so a real model needs the identifier columns above. I have no volume or error figures to share, so size your own files before choosing a parser. What your bank offers and what your ERP imports can also overrule the cleaner design.

## Wrapping up

Compare bank formats as contracts: how much they carry, which identifiers they keep, how they're validated and how they change. ISO 20022 wins on data and costs volume and version handling. CODA and MT940 still work behind an adapter, and PSD2 APIs complement them.

Which of these formats gives your architecture the most trouble today? Let me know your thoughts in the comments.

---

**Examples repository:** every example in this article (the pain.001, pacs.008, CODA, MT940 and camt.053 samples, the PSD2 response, the Java parsers, the MT103 loss report and the diagram) is in <https://github.com/wallaceespindola/demystify-banking-formats>.

Need more tech insights?<br>
Check out my GitHub, LinkedIn, and Speaker Deck.<br>
Happy coding!

Wallace Espindola, Solution Architect

GitHub: <https://github.com/wallaceespindola/><br>
LinkedIn: <https://www.linkedin.com/in/wallaceespindola/><br>
Speaker Deck: <https://speakerdeck.com/wallacese><br>
Email: <wallace.espindola@gmail.com>

**#iso20022 #payments #banking #fintech #softwarearchitecture**
