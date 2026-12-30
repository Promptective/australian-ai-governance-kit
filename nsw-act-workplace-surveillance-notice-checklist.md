# Australian Workplace Surveillance & AI Monitoring Notice Checklist

Before monitoring staff AI usage on work browsers or computers in Australia, confirm state and territory workplace surveillance laws, Privacy Act obligations and industrial consultation duties with your legal adviser.

> General operational checklist only; not legal advice.

## 1. Check jurisdiction rules (where your staff work)

| Jurisdiction | Primary legislation | Core notice requirement before computer/browser monitoring |
| --- | --- | --- |
| **New South Wales (NSW)** | *Workplace Surveillance Act 2005 (NSW)* | At least **14 days' written notice** to employees before surveillance commences (or shorter period only if agreed by the employee; before starting work for new hires). Must state the kind of surveillance, how it is carried out, when it starts, whether it is continuous or intermittent, and whether it is ongoing or for a specified limited period. Must also have a written **computer surveillance policy** notified in advance and applied consistently. |
| **Australian Capital Territory (ACT)** | *Workplace Privacy Act 2011 (ACT)* | At least **14 days' written notice** to workers before surveillance commences, plus a consultation period during that notice window on how the surveillance will be carried out and a clearly notified workplace surveillance policy. |
| **Victoria (VIC)** | *Surveillance Devices Act 1999 (VIC)* | Prohibits certain optical/listening/tracking devices in private spaces; computer monitoring relies primarily on employment contract transparency, Privacy Act compliance and Fair Work consultation terms. |
| **Queensland, WA, SA, TAS, NT** | State Surveillance Devices / Listening Devices Acts + Commonwealth *Privacy Act 1988* | No NSW/ACT-style 14-day computer surveillance statute, though written notice in IT acceptable-use policies, proportionality and listening-device consent for AI meeting scribes remain essential. |

## 2. Pre-rollout checklist (apply the strictest state standard nationwide)

For multi-state Australian teams (or remote staff working from NSW or the ACT), issuing a single 14-day written notice across all Australian employees avoids state-by-state compliance gaps.

- [ ] **Document the lawful purpose:** state clearly why AI monitoring runs (for example: maintaining an AI register, detecting unapproved personal accounts and identifying accidental disclosures of client, health or financial details).
- [ ] **Separate metadata from prompt text:** specify plainly whether you record AI service domains only, or also submitted prompt text and sensitive-detail flags.
- [ ] **State retention periods:** record exact deletion timelines (for example: 7 days for submitted prompt text, 30 days for activity summaries).
- [ ] **Restrict portal access:** limit prompt-history visibility strictly to named security, IT or privacy officers on a need-to-know basis, with audit logging.
- [ ] **Check Fair Work awards and enterprise agreements:** confirm whether consultation clauses apply when introducing new workplace monitoring technology.
- [ ] **Publish the AI Use Policy first:** give staff a clear approved path before monitoring starts (see [`australian-ai-use-policy-template.md`](./australian-ai-use-policy-template.md)).
- [ ] **Issue 14 days' written notice:** email all affected staff and contractors, include notice in new-starter onboarding packs, and keep dated delivery records.
- [ ] **Avoid covert monitoring:** never run covert computer surveillance unless authorised by a magistrate's covert surveillance authority under applicable state law.

## 3. Sample written notice outline (give to Legal to adapt)

1. **What is changing:** Starting on `[Date — at least 14 days ahead]`, `[Organisation name]` will introduce browser AI usage monitoring on work-managed computers across `[Chrome, Microsoft Edge and Brave]`.
2. **How it works:** A managed browser extension records which recognised AI services are used, whether a work or personal account is signed in, and `[whether submitted prompt text / sensitive-detail flags are captured]`. It does not monitor personal devices or non-AI browsing `[confirm exact configuration]`.
3. **Schedule and duration:** Continuous and ongoing during use of managed work browsers.
4. **Access and retention:** Activity summaries are kept for `[30 days]` and prompt text (if enabled) for `[7 days]` in `[AWS Sydney]`, accessible only to `[IT Security / Privacy Officer]`.
5. **Questions and consultation:** Send questions or feedback to `[HR / Privacy contact]` before `[Date]`.

## Related resources

- [How to track employee AI usage (Promptective)](https://www.promptective.ai/shadow-ai)
- [Promptective Trust Centre](https://www.promptective.ai/trust)
