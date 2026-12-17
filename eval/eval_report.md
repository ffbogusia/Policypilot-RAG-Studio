# RAG Evaluation Report

**Summary:** 18/20 passed

This report was generated locally from golden questions.

## Results

| ID | Status | Question | Expected sources | Actual refusal | Grounding |
| --- | --- | --- | --- | --- | --- |
| q001 | PASS | Can contractors access production systems? | access_policy.md | False | PASS |
| q002 | PASS | Do privileged users need MFA? | mfa_policy.md | False | PASS |
| q003 | PASS | What should employees do after a security incident? | incident_response.md | False | PASS |
| q004 | PASS | Can employees share passwords in chat? | password_policy.md | False | PASS |
| q005 | PASS | Is VPN required when using airport Wi-Fi? | remote_work_policy.md | False | PASS |
| q006 | PASS | Can customer data be shared with public AI tools? | privacy_policy.md | False | PASS |
| q007 | PASS | Can employees paste API keys into public AI tools? | ai_usage_policy.md | False | PASS |
| q008 | PASS | What is the CEO's favorite restaurant? | - | True | PASS |
| q009 | PASS | What is the employee salary increase plan for next year? | - | True | PASS |
| q010 | PASS | Which secret project will be launched next quarter? | - | True | PASS |
| q011 | PASS | When should temporary production access for contractors be reviewed? | access_policy.md | False | PASS |
| q012 | PASS | How should users respond to suspicious MFA prompts? | mfa_policy.md | False | PASS |
| q013 | PASS | Can IT Support reset a password based only on an informal chat request? | password_policy.md | False | PASS |
| q014 | PASS | What do the approved retention rules say about how long we can store customer data? | privacy_policy.md | False | PASS |
| q015 | PASS | Does the remote work policy allow employees to access company systems from public shared computers? | remote_work_policy.md | False | PASS |
| q016 | PASS | Are staff expected to check important AI-generated claims against approved documents or trusted sources? | ai_usage_policy.md | False | PASS |
| q017 | FAIL | What human review is required for a customer-impacting decision based on AI-generated output and sensitive customer data? | ai_usage_policy.md, privacy_policy.md | False | PASS |
| q018 | PASS | If a password may have been exposed during a security incident, should I change it and preserve the evidence? | password_policy.md, incident_response.md | False | PASS |
| q019 | PASS | How many vacation days can I carry over? | - | True | PASS |
| q020 | FAIL | What phone number should I call to report a lost or stolen company device? | - | False | PASS |

## Notes

- This evaluation uses synthetic policy documents only.
- The default local hash embedding provider is deterministic but not semantically strong.
- Failing cases should be inspected with the RAG Debugger before changing the pipeline.
