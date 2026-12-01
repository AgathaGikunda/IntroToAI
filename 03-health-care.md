# Unit 1: Health care

*Step 4 of 10*

> **In one sentence:** a health AI score is *evidence* for a clinician, not a diagnosis, and the threshold decides who is missed.

## What a score means

An imaging tool gives a chest scan **0.82**. That means the scan looks a lot like scans from past patients who had the disease.

- ❌ It is **not** an 82% chance of illness.
- ❌ It is **not** a diagnosis.
- ✅ A doctor still has to check.

## The Threshold Lab in 60 seconds

A triage tool scored patients at a **rural clinic that can review only 10 patients**.

| Threshold | Patients flagged | Urgent patients missed | False alarms |
| --- | --- | --- | --- |
| 0.40 | 24 | 2 | 14 |
| 0.60 | 9 | 4 | 1 |

- At **0.40** the clinic can't see everyone it flags.
- At **0.60** it fits its 10 places, but **misses 4 urgent patients**, so it needs a second safety net for them.
- Watch out: "at or above" means a score of **exactly** 0.50 *is* flagged at a 0.50 threshold.

## The cost proxy case

A US care algorithm predicted health-care **costs** instead of **how sick people were**. Patients who got less care for reasons other than health (for example, less access to doctors) looked healthier than they were, so they were offered less help.

## Accountability (WHO)

The World Health Organization says AI in health must be used by **trained people**, **humans stay responsible**, and anyone harmed needs **a way to question the decision**.

## The design brief: what goes wrong in each part

| Part | Weak version | Better version |
| --- | --- | --- |
| Label | Number of past visits (a proxy) | A direct health measure, such as danger signs today |
| Data | Records from a city hospital in another country | Local records, or test on local patients first |
| Threshold | 0.90 "so the nurse is not bothered" | Set from how many patients staff can see |
| Human check | None; the tool decides | A nurse reviews every flag and can overrule |
| Group check | "Not needed, it's 95% accurate" | Compare results for each group before launch |

## Jobs

| Growing | Shrinking roles or tasks |
| --- | --- |
| Nursing professionals | Orderlies |
| Health data and clinical informatics staff | Medical transcription |
| Biomedical engineers | Administrative and medical-secretary work |

## Check yourself

**1.** A clinic lowers its threshold from 0.60 to 0.40. Name one good and one bad result.

<details>
<summary>Show answer</summary>

**Good:** fewer urgent patients are missed (4 → 2). **Bad:** many more false alarms (1 → 14), and 24 flagged patients is more than the clinic can see.

</details>

**2.** Why was "health-care costs" a bad label for "who needs extra care"?

<details>
<summary>Show answer</summary>

It is a **proxy**. People who got less care for reasons other than health (such as less access to doctors) cost less, so they looked healthier than they were.

</details>

---

[← How every AI tool works](02-how-ai-tools-work.md) · [Contents](../README.md#contents) · [Unit 2: Finance →](04-finance.md)
