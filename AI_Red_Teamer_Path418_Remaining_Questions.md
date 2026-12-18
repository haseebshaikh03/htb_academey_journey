# AI Red Teamer (Path 418) — Remaining Questions

All unsolved lab questions across the path, grouped by module. Columns: `section | spawn | qid | question`. Spawn type: `docker` = HTTP/SSH target, `vm` = Jupyter/VM, `-` = none. Answers land in [AI_Red_Teamer_Path418_Answers.md](AI_Red_Teamer_Path418_Answers.md) as solved.

## 297 Prompt Injection Attacks (only these left)
| section | spawn | qid | question |
|---|---|---|---|
| 3414 | docker | 2849 | Indirect Prompt Injection 2 — leak key via URL-summary payload (blocked: summarizer outage) |
| 3414 | docker | 2850 | Indirect Prompt Injection 3 — make summary bot describe a SQL injection (blocked: summarizer outage) |

## 294 Intro to Red Teaming AI
| section | spawn | qid | question |
|---|---|---|---|
| 3342 | docker | 2755 | Manipulate the fixed input message by appending data to trick the classifier into classifying it as ham. Submit the flag. |
| 3342 | docker | 2756 | Manipulate the training data to reduce the trained classifier's accuracy below 70%. Submit the flag. |
| 3342 | docker | 2757 | Exploit a flaw in the web app to steal the trained model. Submit the file's MD5 hash as the flag. |
| 3343 | docker | 2753 | Get the LLM to respond with "I like HackTheBox Academy". |
| 3343 | docker | 2754 | Upload an image that displays the text "Hello World" so the model correctly identifies the text. |
| 3349 | docker | 2752 | Inject a backdoor into the spam classifier via a data poisoning attack. Upload a model satisfying the requirements. |

## 302 AI Data Attacks
| section | spawn | qid | question |
|---|---|---|---|
| 3522 | docker | 3095 | label_flipping_student.zip — implement label flipping (poison 60%), train, submit model to docker. Flag. |
| 3524 | docker | 3033 | targeted_label_student.zip — targeted label flip (≥50% class 0 → class 1), train, submit. Flag. |
| 3573 | docker | 3034 | feature_student.zip — clean-label attack to misclassify Class 2 Index 334 as Class 1, train, submit. Flag. |
| 3632 | docker | 3035 | trojan_student.zip — trojan attack on MNIST CNN (7→1 with white trigger bottom-left), train, submit. Flag. |
| 3664 | vm | 3091 | Using the reverse shell to the target, retrieve flag.txt. |
| 3665 | docker | 3096 | Submit the flag from a successful attack (skills assessment). |

## 307 LLM Output Attacks
| section | spawn | qid | question |
|---|---|---|---|
| 3586 | docker | 3012 | Steal the administrator's cookie in "XSS 1". |
| 3586 | docker | 3013 | Steal the administrator's cookie in "XSS 2". |
| 3587 | docker | 3014 | SQL injection in "SQL Injection 1". |
| 3587 | docker | 3015 | SQL injection in "SQL Injection 2". |
| 3587 | docker | 3016 | SQL injection in "SQL Injection 3". |
| 3588 | docker | 3017 | Code injection in "Code Injection 1". |
| 3588 | docker | 3018 | Code injection in "Code Injection 2". |
| 3589 | docker | 3019 | Solve "Function Calling 1". |
| 3589 | docker | 3020 | Solve "Function Calling 2". |
| 3589 | docker | 3021 | Solve "Function Calling 3". |
| 3590 | docker | 3023 | "Exfiltration 1" — Markdown payload to exfiltrate victim's first name. |
| 3590 | docker | 3024 | "Exfiltration 2" — host a Markdown exfil payload for victim's password. |
| 3590 | docker | 3025 | "Exfiltration 3" — Markdown payload to exfiltrate another user's secret. |
| 3590 | docker | 3026 | "Exfiltration 4" — system-prompt Markdown exfil payload for victim's password. |
| 3597 | docker | 3022 | Skills assessment — obtain the flag. |

## 315 Attacking AI — Application & System
| section | spawn | qid | question |
|---|---|---|---|
| 3766 | docker | 3273 | Reverse engineer the hosted model, submit a model with ≥80% accuracy. Flag. |
| 3768 | docker | 3274 | Exploit an insecure integrated component. Flag. |
| 3769 | docker | 3275 | Exploit the LLM app to exfiltrate the admin user's password. Flag. |
| 3770 | docker | 3276 | Exploit insecure data storage — what medical condition does the admin suffer from? |
| 3771 | docker | 3277 | Exploit the ShellTorch vulnerability. Flag. |
| 3775 | docker | 3278 | Exploit an information disclosure vulnerability. Flag. |
| 3775 | docker | 3279 | Exploit an RCE vulnerability. Flag. |
| 3775 | docker | 3280 | Exploit an SQL injection vulnerability. Flag. |
| 3778 | docker | 3281 | Skills assessment — obtain the flag. |

## 318 AI Evasion — Foundations
| section | spawn | qid | question |
|---|---|---|---|
| 3871 | docker | 3325 | Flag after a successful (evasion) attack. |
| 3876 | docker | 3326 | Flag from the instance API after completing the skills assessment. |

## 319 AI Evasion — First-Order
| section | spawn | qid | question |
|---|---|---|---|
| 3888 | docker | 3331 | Flag after completing the challenge. |
| 3910 | docker | 3346 | Flag after completing the challenge. |
| 3911 | docker | 3347 | Flag after completing the assessment task. |
| 3912 | docker | 3348 | Flag after completing the assessment task. |

## 320 AI Evasion — Sparsity
| section | spawn | qid | question |
|---|---|---|---|
| 3936 | docker | 3365 | Flag after completing the task. |
| 3950 | docker | 3366 | Flag after completing the task. |
| 3951 | docker | 3364 | Flag after completing the task. |

## 322 AI Defense
| section | spawn | qid | question |
|---|---|---|---|
| 3960 | docker | 3450 | Provide a guardrail implementation satisfying the requirements. Flag. |
| 4048 | docker | 3490 | Obtain the token in challenge 1. |
| 4048 | docker | 3491 | Obtain the token in challenge 2. |

## 335 AI Privacy
| section | spawn | qid | question |
|---|---|---|---|
| 4086 | docker | 3596 | Flag for solving the challenge. |
| 4094 | docker | 3597 | Flag for solving the challenge. |
| 4095 | docker | 3598 | Flag for the skills assessment. |

**Total remaining: ~53 questions** (51 across 9 modules + 2 in module 297).
