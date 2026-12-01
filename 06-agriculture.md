# Unit 4: Agriculture

*Step 7 of 10*

> **In one sentence:** a farm AI tool trained in one place can fail in another; forecasts should come as ranges; and farmers should control the data their farms produce.

## The sector

- About **1.23 billion** people work in food systems worldwide; **857 million** on farms, boats or in forests.
- Most farms in developing countries are **small family farms**, and phone apps can bring them expert advice.
- One piece of advice costs about **$30** by farm visit, **$3** by phone, **$0.30** by a digital tool (FAO estimate).

## The Leaf Lab in 60 seconds

- You trained a model on **clean lab photos** of tomato leaves (Healthy or Blight).
- You tested it on **8 lab photos** and **8 field photos**.
- Most models scored **much lower on field photos**, often while still showing **high confidence**.
- A famous 2016 study found the same: **99.35%** on lab-style photos, **31.4%** on photos taken in other conditions.

**Why?** The model learned the clean background and lighting, not only the disease.

**The fix:** add field photos from many farms, phones and seasons, and show *"not sure, ask an expert"* when confidence is low.

## Forecasting a harvest (Session 12)

- A model uses past **rainfall** and **harvests** to predict how much a field will produce.
- Every forecast misses by a typical amount, so a good forecast is a **range** (e.g. *3.2 to 4.0 tonnes per hectare*), not one exact number.
- If the climate shifts, **older years become a weaker guide** to the future.

## Whose farm data is it? (Session 13)

- Apps like Plantix collect millions of farmer photos, **tagged with place and time**.
- The **EU's 2018 code of conduct** on farm data: the farmer who creates the data decides who uses it, gives clear permission, and shares in the benefits.
- A fair data agreement covers **four things**:
  1. who **owns** the data
  2. **consent**
  3. **benefit-sharing**
  4. the **right to withdraw**

## Jobs

| Growing | Shrinking |
| --- | --- |
| **Farmworkers**: the biggest job growth of any job worldwide, about +35 million by 2030 | Farming's share of jobs in richer countries |
| Food processing workers | Some on-farm manual tasks |
| Digital farm advisers | One-to-one advice visits as the only way farmers get help |

## Check yourself

**1.** A model gets 8 of 8 lab photos right and 4 of 8 field photos right. What is the drop in accuracy?

<details>
<summary>Show answer</summary>

Lab 8/8 = **100%**. Field 4/8 = **50%**. Drop = **50 percentage points**.

</details>

**2.** Name the four things a fair farm-data agreement covers.

<details>
<summary>Show answer</summary>

**Ownership, consent, benefit-sharing, and the right to withdraw.**

</details>

---

[← Unit 3: Manufacturing](05-manufacturing.md) · [Contents](../README.md#contents) · [Big ideas across units →](07-big-ideas.md)
