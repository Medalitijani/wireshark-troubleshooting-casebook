# Network troubleshooting case — [protocol / symptom]

> Replace every bracketed field. Do not publish identifying addresses, hostnames, MAC addresses, credentials, or customer data.

## 1. Incident summary

- **Date / environment:** [date and lab environment]
- **Severity:** [low / medium / high — explain impact]
- **Affected endpoint or service:** [sanitized identifier]
- **Observed symptom:** [what the user or test observed]
- **Expected behavior:** [what should have happened]

## 2. Reproduction

1. [Step one]
2. [Step two]
3. [Step three]

Record the exact command or action and relevant client configuration.

## 3. Capture details

- **Capture interface:** [interface]
- **Capture scope:** [host / subnet / test]
- **Display filter:** `[filter]`
- **Relevant frame numbers:** [capture-specific frame numbers]
- **Related stream / transaction:** [if applicable]

## 4. Packet-level observations

| Order | Packet / event | Observed fields | Evidence |
|---|---|---|---|
| 1 | [request] | [source, destination, flags, query, etc.] | [frame / screenshot] |
| 2 | [response] | [observed values] | [frame / screenshot] |

Only describe what is visible in the capture. Do not infer a cause from a packet sequence alone.

## 5. Interpretation

- **Confirmed facts:** [facts directly supported by the capture]
- **Hypotheses:** [possible explanations, clearly labelled]
- **Confidence:** [high / medium / low and why]
- **What the capture cannot prove:** [limitations]

## 6. Next diagnostic actions

1. [Check that can confirm or reject the leading hypothesis]
2. [Alternative check]
3. [Retest and expected result]

## 7. Outcome

- **Resolution:** [resolved / not resolved / inconclusive]
- **Retest evidence:** [what changed and what was observed]
- **Lessons learned:** [short technical takeaway]

## 8. Privacy and reproducibility

- [ ] Identifying values are sanitized.
- [ ] Screenshots show only relevant traffic.
- [ ] Filters and reproduction steps are documented.
- [ ] Capture-specific frame numbers are not presented as universal values.
- [ ] Confirmed observations are separated from hypotheses.
