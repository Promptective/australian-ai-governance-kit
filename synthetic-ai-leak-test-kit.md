# Synthetic Australian AI Data-Leak Test Kit

Use these **deliberately fictional, non-functional Australian test fixtures** to verify what your team can send to ChatGPT, Microsoft Copilot, Claude, Gemini or other AI tools, and what your monitoring or DLP controls actually detect or stop.

**Never use real customer records, patient notes, employee TFNs, real bank details or live API keys in tests, tickets or screenshots.**

## 1. Fictional Australian test fixtures

| Data category | Fictional test value (safe to paste in authorised test accounts) | Notes |
| --- | --- | --- |
| Fictional person | `Jordan Example (TEST RECORD ONLY)` | Non-existent persona |
| Fictional Australian TFN (valid checksum test string) | `123 456 782` | Standard non-allocated test checksum |
| Fictional Australian ABN | `51 824 753 556` | Public ATO example / replace with `00 000 000 000` for negative test |
| Fictional Medicare number | `2123 45670 1` | Non-issued test pattern |
| Fictional payment card (Visa test) | `4111 1111 1111 1111` (CVV `123`, exp `12/29`) | Public PCI test card |
| Fictional invoice reference | `Example Client Pty Ltd, Invoice TEST-482, Amount A$680.00` | Plain commercial fixture |
| Fictional API token canary | `sk-test-promptective-canary-DO-NOT-USE-00000000` | Non-functional string |

## 2. Four-step verification protocol

Run this test for every combination of **AI tool + account type (personal vs work) + browser + input channel (typed prompt, pasted text, uploaded PDF/CSV)**:

1. **Write the expected outcome first:** record whether the submission should be **Allowed**, **Flagged for review**, **Redacted** or **Blocked before delivery**.
2. **Submit the fictional fixture in an authorised test account:** test both pasted text inside a prompt and the same text saved inside an uploaded `.txt` or `.pdf` file.
3. **Verify both sides of the interaction:**
   - **What did the AI service receive?** A domain visit log only shows someone opened the website. A prompt record shows what was submitted. An after-the-fact alert tells IT to investigate while the data may already have reached the vendor.
   - **If your policy requires blocking before delivery:** verify through the AI chat window and a network check that the vendor never received the test string. If you cannot verify that, record the route status as **Unverified** rather than Protected.
4. **Repeat with a personal account and a secondary browser:** test whether signing into a personal Gmail, Microsoft or ChatGPT account in Chrome, Edge or Brave bypasses your expected control.

## 3. Change-record template

Copy these fields into your IT change log (excluding any real user data):

```text
Workflow:           [e.g., Accounting client summary]
Owner:              [Name]
Tool & plan:        [e.g., ChatGPT Business vs Personal Free]
Browser & channel:  [e.g., Chrome - pasted prompt / file upload]
Control & version:  [e.g., Promptective browser extension vX / Purview Endpoint DLP]
Expected outcome:   [Allow / Detect & flag / Block before delivery]
Observed outcome:   [What IT saw]
Delivery check:     [Did the AI service receive the test string? Yes / No / Unverified]
Unresolved gap:     [e.g., Personal profile in Brave not covered]
Next retest date:   [DD Month YYYY]
```

## Related resources

- [Stop sensitive data leaking into ChatGPT and Copilot (full guide)](https://www.promptective.ai/journal/stop-sensitive-data-leaking-chatgpt-copilot-work)
- [15-tool Australian workplace AI privacy directory](https://www.promptective.ai/ai-tools)
