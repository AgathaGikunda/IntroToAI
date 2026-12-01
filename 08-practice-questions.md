# Practice questions

*Step 9 of 10*

Try these like a mini exam: **pick one answer**, *then* click to check. Write your answers down first so you can't cheat yourself!

## Health care

**1.** A skin-check app gives a photo of a mole a score of 0.88. Which statement is best?

- **A.** There is exactly an 88% chance that this person has skin cancer.
- **B.** The photo looks like past cancer photos it learned from; a doctor should check.
- **C.** The app has been right on 88 out of every 100 photos it has checked.
- **D.** The mole is 88% abnormal, so it must be removed straight away.

<details>
<summary>Show answer</summary>

**B.** A score says how much a case looks like past positive cases. It is not a diagnosis or an exact chance.

</details>

**2.** A clinic can review 20 patients a day. At a threshold of 0.30, its triage tool flags 45 patients. What should the clinic do?

- **A.** Lower the threshold so that no urgent patient is ever missed.
- **B.** Keep 0.30 and choose 20 of the flagged patients at random.
- **C.** Stop using the tool and see patients in the order they arrive.
- **D.** Raise the threshold to fit 20 places, and plan how to catch the extra misses.

<details>
<summary>Show answer</summary>

**D.** Flagging more patients than staff can see helps no one. Fit the threshold to capacity and add a safety net for misses.

</details>

**3.** A hospital wants to find patients who need extra help at home. It measures how many times each patient called the hospital helpline. Who could this misjudge?

- **A.** Patients who are very sick and call often.
- **B.** Patients who live close to the hospital.
- **C.** Patients without a phone, or who do not speak the helpline's language.
- **D.** No one, because calls always show who needs help.

<details>
<summary>Show answer</summary>

**C.** Proxy test: people without a phone call less for reasons that have nothing to do with need.

</details>

**4.** An AI tool marks a patient's X-ray as normal. The doctor signs it off without looking. The patient was ill. Which statement matches the WHO principle on accountability?

- **A.** The doctor and hospital stay responsible, and the patient needs a way to challenge the decision.
- **B.** Only the software company is responsible, because its tool made the mistake.
- **C.** No one is responsible, because a machine made the decision.
- **D.** The patient should have checked the X-ray for themselves.

<details>
<summary>Show answer</summary>

**A.** WHO: humans stay accountable, and people harmed need a way to challenge the decision.

</details>

## Finance

**5.** A bank lowers the threshold on its card-fraud tool. What is most likely to happen?

- **A.** Fewer frauds are caught, and fewer honest cards are blocked.
- **B.** The tool becomes more accurate for every customer.
- **C.** More honest customers get a block or a second check, and fewer frauds slip through.
- **D.** Nothing changes for customers; only the number on the screen changes.

<details>
<summary>Show answer</summary>

**C.** A lower threshold flags more: fewer misses, more false alarms.

</details>

**6.** A lender's scorecard gives points for "years living at the same address". Who could be unfairly marked down?

- **A.** People with high incomes.
- **B.** Young people and people who moved for work or study, even if they always repay.
- **C.** People who already own a home.
- **D.** No one, because address history always shows who is reliable.

<details>
<summary>Show answer</summary>

**B.** Moving house says nothing about repaying. It is a proxy that marks down young and mobile people.

</details>

**7.** An applicant scores 47. The cut-off is 50. Which denial letter is fairest?

- **A.** "Your application has been declined by our system."
- **B.** "You scored 47. Please do not apply again."
- **C.** "Our AI decided you are high-risk. All decisions are final."
- **D.** "You scored 47; the cut-off is 50. Main reason: no record of on-time payments. Paying a bill on time for 6 months adds points."

<details>
<summary>Show answer</summary>

**D.** A fair letter gives the score, the main reason and a step that would help.

</details>

**8.** A fairer scorecard adds a "review band". What does that mean?

- **A.** Applicants just below the cut-off are checked by a person instead of getting an automatic no.
- **B.** Applicants pay a fee to have their score reviewed.
- **C.** The bank checks the AI tool once a year.
- **D.** Everyone below the cut-off is refused more quickly.

<details>
<summary>Show answer</summary>

**A.** The review band sends close cases to a person instead of an automatic "no".

</details>

## Manufacturing

**9.** A defect camera is trained on 300 photos of good parts and 10 photos of cracked parts. What problem is most likely?

- **A.** It raises far too many false alarms on good parts.
- **B.** It leans towards "Good", so it misses cracked parts.
- **C.** It cannot recognise good parts at all.
- **D.** It will be 100% accurate, because it saw so many photos.

<details>
<summary>Show answer</summary>

**B.** With so few defect examples, the model leans towards "Good" and misses defects.

</details>

**10.** A camera was trained only on cracked parts. The factory now gets parts with scratches. What should the team do?

- **A.** Lower the threshold so the camera flags far more parts of every kind as defects.
- **B.** Keep the model as it is, because it was very accurate on cracks last month.
- **C.** Add scratched parts to training, retrain, then test on new scratched parts.
- **D.** Test it again using the same scratched photos they just used to train it.

<details>
<summary>Show answer</summary>

**C.** A model only knows faults it was shown. Retrain with the new fault, then test fairly on unseen parts.

</details>

**11.** A factory in the EU wants cameras that tell managers when workers look bored or stressed. Under the EU AI Act, this is…

- **A.** allowed, as long as workers agree by email.
- **B.** high-risk, but allowed if workers are told first.
- **C.** allowed, because the factory already has cameras.
- **D.** banned: tools that guess workers' emotions are not allowed at work.

<details>
<summary>Show answer</summary>

**D.** Emotion recognition at work is banned. Monitoring workers (B) is high-risk, but this tool goes further.

</details>

**12.** What is predictive maintenance?

- **A.** Using sensor readings, such as vibration, to fix a machine before it fails.
- **B.** Fixing a machine only after it breaks down.
- **C.** Servicing every machine every three months, whatever its condition.
- **D.** Replacing all the factory's machines with robots.

<details>
<summary>Show answer</summary>

**A.** Predictive maintenance uses sensor data to act before a failure. B is fixing on breakdown; C is scheduled servicing.

</details>

## Agriculture

**13.** A leaf model gets 100% on lab photos but 50% on field photos. What is the most likely reason?

- **A.** The farmer's phone camera is broken.
- **B.** Field photos have soil, shadows and many leaves, unlike its training photos.
- **C.** Plant disease looks different in every country, so AI can never work on farms.
- **D.** The model forgot what it learned overnight.

<details>
<summary>Show answer</summary>

**B.** The model learned lab backgrounds and light. Field photos look different, so accuracy drops.

</details>

**14.** Which harvest forecast is most useful to a farmer?

- **A.** "Exactly 3.2 tonnes per hectare."
- **B.** "More than last year."
- **C.** "Between 2.8 and 3.6 tonnes per hectare in a normal-rain year."
- **D.** "3.2 tonnes per hectare, guaranteed by the model."

<details>
<summary>Show answer</summary>

**C.** Forecasts miss by a typical amount, so a range is honest and more useful.

</details>

**15.** A farming app wants to sell farmers' photos and locations to a fertiliser company. Which approach fits the EU code on farm data?

- **A.** Ask each farmer first, explain the use, and share the benefits.
- **B.** Sell it, because the company built the app that collected it, so the company owns it.
- **C.** Sell it after removing the farmers' names, without asking.
- **D.** Never collect any farm data at all.

<details>
<summary>Show answer</summary>

**A.** The farmer who creates the data decides who uses it, gives permission and shares in benefits.

</details>

**16.** According to the World Economic Forum (2025), which job is expected to grow the most worldwide by 2030?

- **A.** Bank tellers
- **B.** Medical transcriptionists
- **C.** Data-entry clerks
- **D.** Farmworkers

<details>
<summary>Show answer</summary>

**D.** Farmworkers: about +35 million by 2030, the largest growth of any job. The others are shrinking.

</details>

## How did you do?

| Score | What to do next |
| --- | --- |
| 14–16 | You're ready. Try the short answers next. |
| 10–13 | Reread the pages for the units where you lost points. |
| Under 10 | Go back to [Key words](01-key-words.md) and [How every AI tool works](02-how-ai-tools-work.md), then try again. |

---

[← Big ideas across units](07-big-ideas.md) · [Contents](../README.md#contents) · [Short-answer practice →](09-short-answers.md)
