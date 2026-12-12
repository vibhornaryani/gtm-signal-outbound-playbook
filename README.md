# Signal-based outbound playbook

How I build a signal-driven outbound motion in Clay, from the first job post pulled to the email in the sequencer. The worked example is **Docxster**, an AI document-processing tool for US and Canada customs brokers, where I was the GTM engineer.

No lead data or client copy is in this repo. The prompts in [`prompts/`](prompts) are the generic patterns behind the build, with the customs vocabulary swapped for placeholders.

---

## The problem

Docxster sells to two kinds of buyers who never fill in a form:

- **Customs brokers and freight forwarders** whose entry writers retype invoices, packing lists and bills of lading into the filing system.
- **Importers with in-house customs teams** doing the same work inside a manufacturer.

A list of "logistics companies" does nothing here. The job was to find the ones feeling the pain **this month** and reach the person who owns it.

## The architecture

```
Signal source ──► Companies table ──► ICP gate ──► People table ──► Copy ──► Sequencer
 (dated event)     dedupe + enrich     (cheap)      find, verify      Claude    PlusVibe
                                                    rank, cap         JSON      + HeyReach
```

Two Clay tables, on purpose: enrichment credits are spent on people **only after** the company clears the ICP gate. Credit discipline is the reason for the layout.

---

## The three signals

### Signal 1: hiring for the role the product replaces
Companies posting **customs entry writer, import coordinator, customs clerk** roles in the US or Canada in the last 30 days. If they are hiring someone to key documents, they have the problem today.

Dedupe on company domain + role, and keep a seen-companies list across runs so a re-posted job does not pay for enrichment twice. Keep the job description text: it feeds the ICP gate and the email.

**The audit that fixed it.** The client sent 18 jobs he could see on LinkedIn. I traced every one:

| Outcome | Count | Why |
|---|---|---|
| In Clay and routed | 3 | Working as built |
| In Clay but filtered out | 2 | HQ-country filter |
| Never pulled | 13 | Title not in the search list |

Two root causes: the search matched 3 exact titles while LinkedIn matches keywords in the description, and the filter used **headquarters country**, which dropped **45 US jobs** at global forwarders whose US desks file entries every day. The fix: a wider title list (customs brokerage, customs compliance, trade compliance, CHB, import analyst...) and filtering on **job location** instead of HQ.

### Signal 2: a new leader in the seat
People who started in the last 30 to 90 days as head of customs, trade compliance or import operations. New owners review tools and processes in their first quarter.

### Signal 3: website visitors
A daily pull of companies visiting the client's site, kept to **high and medium match strength** after the first batch came back mostly off-target. Customs brokers get the broker message; everyone else gets copy about their own document workflow (supplier invoices, POs, freight bills).

---

## Context signals that pick the angle

Each contact also gets company-level flags. They do not decide **who** gets an email, they decide **what it opens with**:

- Files with partner agencies such as FDA or USDA (more data per entry)
- Runs cross-border or USMCA freight
- Already keeps a parts or classification database
- Time in current role

### Importer tiering (A / B / C)
For importers, a research step scores three things, one point each:

- 2 or more entities importing into the US
- 2 or more ERP systems
- At least one acquisition in the last 12 months

A = 2 to 3 points, B = 1, C = 0. Before running it on 468 companies I tested two models on 6 known accounts: the expensive model got all 6 right at about $0.22 per company; the cheap one was about 50x cheaper but miscounted entities and got an acquisition date wrong on 2 of 6. The client chose with the numbers in front of him.

---

## Picking the person

The first version of the people finder returned "VP Corporate Administration" and bare "Director" titles. The prompt only checked employer and country, and was told to always return 3 people, so it padded.

The fix ([`prompts/function-gated-finder.md`](prompts/function-gated-finder.md)):

1. **Function rule.** Only people in the function that owns the problem. Reject senior people in other functions by name (communications, HR, finance, IT, sales...).
2. **Rank best-first** by how directly they own the process.
3. **Return an empty list** rather than pad.
4. **Size-based titles.** Under 50 staff, the owner or VP. Larger, the director or manager of the function.
5. **A priority score** ([`prompts/contact-priority.md`](prompts/contact-priority.md)) so the person named in the company's own job post goes first.

## Writing the email

One Claude call returns the whole 4-email sequence as strict JSON ([`prompts/sequence-json.md`](prompts/sequence-json.md)). The rules that mattered most:

- Use **only signals present in the row**. A blank field is never mentioned, never invented.
- Lead with the operational pain in the buyer's own vocabulary, never with "AI".
- The call to action is a **document ask** ("send two of your messiest past shipments, I'll send back the output"), not "30 minutes of your time".
- Run only on rows with a verified email, so no money is spent writing to people who will bounce.

For website visitors I later added a personalised first two lines from the person's posts, company news or a live job post, always with the source link and date so it can be checked. Tested on 7 real visitors: one model found a usable, dated hook for 6 of 7, the cheaper one for 4 of 7. No hook found means the standard copy goes out.

---

## What I would tell anyone building this

1. **Audit the signal against what a human sees.** Pull 15 to 20 examples by hand and trace each one through the table. That is how the 13 missing jobs were found.
2. **Filter on where the work happens, not where the head office is.**
3. **Two tables, gate before you enrich.**
4. **Make the finder allowed to say "nobody".**
5. **Test the cheap model against the expensive one on known accounts before running the full list.**

---

Built by [Vibhor Naryani](https://www.linkedin.com/in/vibhor-naryani), GTM Engineer. Stack: Clay, Apollo, Findymail, Claude, PlusVibe, HeyReach.
