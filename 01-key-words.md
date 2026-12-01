# Key words

*Step 2 of 10*

These words come up in every unit. If you can explain each one **with an example**, you're ready for most of the exam.

## Words about how a model learns

| Word | What it means | Example from class |
| --- | --- | --- |
| **Model** | A program that learned patterns from examples and uses them to guess about something new | The leaf model that says Healthy or Blight |
| **Training data** | The examples a model learns from | 12 Healthy + 12 Blight leaf photos |
| **Label** | The right answer people attached to each training example | "Good" or "Defect" on each part photo |
| **Test data** | New examples the model has never seen, used to check it | Bag B test cards T01–T10 |
| **Fair test** | Testing only on examples that were *not* used in training | Never putting L or F leaf photos into training |

## Words about a model's answers

| Word | What it means | Example from class |
| --- | --- | --- |
| **Score** | A number from 0 to 1; higher = "looks more like the cases it was taught to flag" | A chest scan scored 0.82 |
| **Threshold** | The cut-off score: at or above it, the case is flagged | The clinic set its threshold at 0.60 |
| **Confidence** | How sure the model *says* it is. It can be confident and still wrong | "Healthy, 95%" on a sick leaf |
| **Accuracy** | Number right ÷ number tested | 6 right of 8 = 75% |
| **Miss** (false negative) | It was a real problem, but the tool said it was fine | A cracked part called "Good" |
| **False alarm** (false positive) | It was fine, but the tool flagged it | A healthy patient flagged as urgent |
| **Forecast range** | A prediction given as low–high, because models miss by a typical amount | "3.2 to 4.0 tonnes per hectare" |

## Words about fairness and responsibility

| Word | What it means | Example from class |
| --- | --- | --- |
| **Proxy** | A stand-in measure used because the real thing is hard to measure. It can be unfair | Health-care costs used instead of how sick someone is |
| **Bias** | A tool works worse for some groups, often because of its data or its proxy | A scorecard that marks down people with no credit card |
| **Human in the loop** | A trained person checks the output and can overrule it | A nurse reviews every flag |
| **Accountability** | Someone stays responsible, and people harmed can challenge the decision | The WHO principle in the health unit |
| **Red team** | A group that tries to find weaknesses in a design before it is used | Red-teaming the fair scorecard |
| **Change log** | A record of what changed in a design and why | Logging a new label after the red team |

## Check yourself

**1.** A model says "Blight, 97%". Is that its accuracy or its confidence?

<details>
<summary>Show answer</summary>

**Confidence.** It is how sure the model says it is about *this* photo. Accuracy is worked out by testing many photos and counting how many it got right.

</details>

**2.** A tool calls a fraudulent payment "OK". Miss or false alarm?

<details>
<summary>Show answer</summary>

**Miss** (false negative): there was a real problem and the tool said it was fine.

</details>

---

[← Start here](00-start-here.md) · [Contents](../README.md#contents) · [How every AI tool works →](02-how-ai-tools-work.md)
