# How every AI tool works

*Step 3 of 10*

Every tool we studied, from the triage helper to the leaf app, follows the **same six steps**. If a question confuses you, ask: *which step is going wrong here?*

```mermaid
flowchart LR
    A["Step 1: Collect data"] --> B["Step 2: Label it"] --> C["Step 3: Train the model"]
    C --> D["Step 4: Test it fairly"] --> E["Step 5: Set a threshold"] --> F["Step 6: Use it with a human"]
```

1. **Collect data.** Many examples: scans, loan records, part photos, leaf photos, sensor readings.
2. **Label it.** People attach the right answer to each example. A bad label (a proxy) teaches the wrong thing.
3. **Train the model.** It looks for patterns that separate the labels.
4. **Test it fairly.** Use new examples it has never seen, and check each group separately.
5. **Set a threshold.** Decide what score counts as a flag. This trades misses against false alarms.
6. **Use it with a human.** A trained person checks the output, can overrule it, and stays accountable.

## Three things that go wrong again and again

> **1. The data is not like the real world.**
> A model trained on city hospital patients, lab leaf photos or one kind of defect does worse on anything different.

> **2. The label is a proxy.**
> Cost instead of illness; card history instead of reliability.
> **The proxy test:** *who gets less of this measure for reasons that have nothing to do with what we really want?*

> **3. One number hides a group.**
> "95% accurate" overall can still mean the tool fails one group badly. Always check groups separately.

## Misses vs false alarms

Moving the threshold **never makes the model smarter**. It only moves the cut-off.

| If you… | You flag… | Misses | False alarms |
| --- | --- | --- | --- |
| **Raise** the threshold | fewer cases | go **up** | go **down** |
| **Lower** the threshold | more cases | go **down** | go **up** |

The right threshold depends on **which mistake is worse** and **how many cases people can check**.

## Check yourself

**1.** A school raises the threshold on a tool that flags students who may fail. What happens to misses?

<details>
<summary>Show answer</summary>

**Misses go up.** Fewer students are flagged, so more students who really need help are not flagged.

</details>

**2.** A tool is 95% accurate overall. Why might that still be a problem?

<details>
<summary>Show answer</summary>

The 5% it gets wrong could all be in one group. Check the results **for each group separately**.

</details>

---

[← Key words](01-key-words.md) · [Contents](../README.md#contents) · [Unit 1: Health care →](03-health-care.md)
