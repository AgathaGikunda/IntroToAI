# Unit 3: Manufacturing

*Step 6 of 10*

> **In one sentence:** factory AI mostly checks quality and predicts breakdowns; it learns only the faults it was shown, and it changes workers' tasks more than it removes jobs.

## The two main uses

1. **Cameras** that check parts for defects.
2. **Sensors** that predict when a machine will fail.

## The Defect Lab in 60 seconds

- Your camera model learned from **10 good** and **5 torn** parts, then you tested it on bag B (T01–T10).
- Most models **missed more defects than they raised false alarms**, because they saw far more good examples and leaned towards "Good".
- In a car factory a **miss is worse**: a bad part can end up in a car.

## A new kind of fault (Session 10)

The model met a fault it had **never seen** (stained parts, N01–N05) and called most of them "Good".

**The fix:** add examples of the new fault to training → retrain → test again on parts it has **not** seen.

## The Sensor Lab: three kinds of maintenance

| Kind | What it means |
| --- | --- |
| Fix on breakdown | Repair it after it breaks |
| Scheduled | Service it on a timetable, whatever its condition |
| **Predictive** | Use sensor data (like vibration) to fix it **before** it fails |

You set an alert threshold on vibration: **low** = more false alerts; **high** = a missed failure. Same trade-off as triage and fraud.

## Watching workers

- **2024:** France's privacy regulator fined **Amazon France Logistique €32 million** for using scanner data to track workers too closely.
- **EU AI Act:** tools that **guess workers' emotions are banned** at work. Tools that **monitor** workers are **high-risk**, and workers must be told first.

## The task map

| What happens to the task | Example |
| --- | --- |
| **AI takes over** | Routine checking and recording |
| **Changes** | The inspector now reviews the camera's flags |
| **Stays human** | Judgement, repair, taking responsibility |

## Two lenses

The world's most advanced factories are in richer countries, but **Morocco, Mexico, Thailand and Malaysia** are growing fast as places where cars and electronics are made, creating new technician jobs.

## Jobs

| Growing | Shrinking |
| --- | --- |
| Semiconductor technicians | Checking parts by eye (a task) |
| Connected-sensor (Internet of Things) specialists | Stock-keeping and material-recording clerks |
| Industrial machinery maintenance mechanics | Routine machine-operation tasks |

## Check yourself

**1.** Why did most Defect Lab models miss defects more often than they raised false alarms?

<details>
<summary>Show answer</summary>

They saw **far more good examples** (10) than defect examples (5), so they **leaned towards "Good"**.

</details>

**2.** A manager wants a camera that tracks whether workers are smiling. Allowed under the EU AI Act?

<details>
<summary>Show answer</summary>

**No.** Guessing workers' emotions at work is **banned**.

</details>

---

[← Unit 2: Finance](04-finance.md) · [Contents](../README.md#contents) · [Unit 4: Agriculture →](06-agriculture.md)
