[![Saksham Agrawal — Backend development and applied AI](./assets/profile.svg)](https://www.sakshamagrawal.xyz/)

**[Portfolio](https://www.sakshamagrawal.xyz/)** &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/saksham-agarwal91108/) &nbsp; · &nbsp; [LeetCode](https://leetcode.com/u/Saksham91108/) &nbsp; · &nbsp; [Email](mailto:saksham91108@gmail.com)

I’m Saksham, a second-year computer science student at GLA University, Mathura, specialising in AI and Data Analytics. I build APIs in Python and interfaces in React. My favourite part is tracking down a bug and writing the test that catches it next time.

**I’m open to software engineering internships.**

## What I’m building

### [SplitGreen](https://github.com/saksham91108/SplitGreen/tree/clean-structure) · Shared expenses

I led backend development on our four-person team. We built SplitGreen so friends can scan a receipt, split expenses and see who still owes money. I’m working on making those balances clearer on mobile and testing settlements with pytest.

One detail I like is how we simplify repayments. If Asha owes Dev ₹300 and Dev owes Riya the same amount, Dev can sit out the transfer.

![Two debts become one payment. Asha pays Riya ₹300 directly to settle both debts.](./assets/settlement.svg)

[Settlement algorithm](https://github.com/saksham91108/SplitGreen/blob/clean-structure/backend/services/settlement_algo.py) · [Receipt parsing](https://github.com/saksham91108/SplitGreen/blob/clean-structure/backend/routers/receipts.py) · [Authentication](https://github.com/saksham91108/SplitGreen/blob/main/backend/routers/auth.py)

### More projects

- **[CityFever](https://www.sakshamagrawal.xyz/#work)** · I led a six-person team that built a tool to group duplicate civic complaints, prioritise urgent reports and route them to the right department. We won **first place at ML Manthan 4.0**.
- **[Career-AI](https://github.com/saksham91108/career-ai)** · I built a résumé review tool that separates [rule-based scoring](https://github.com/saksham91108/career-ai/blob/main/backend/app/services/scorer.py) from AI feedback. You can see which skills matched a role and ask follow-up questions.
- **[ResumeWright](https://github.com/saksham91108/resumewright)** · I [added the FastAPI web app](https://github.com/saksham91108/resumewright/pull/3) to our team’s portfolio generator. Upload a résumé, pick one of four templates and download the HTML and CSS.

## Research

**Can a model recognise both objects but mix up their colours?**

Imagine a red cup beside a blue book. A model that describes a blue cup and a red book has recognised both objects and both colours, but paired them incorrectly. That’s a *feature binding* error.

My team and I compared Qwen2.5-VL and LLaVA on the same scenes before and after adding blur, noise, rotation or changes in brightness. We looked at how often each model kept the attributes with the right objects.

## Open source

GirlScript Summer of Code 2026 contributor.

- **TermUI** · Added test helpers to find [one widget](https://github.com/Karanjot786/TermUI/pull/575) or [all matching widgets](https://github.com/Karanjot786/TermUI/pull/1058) by text or type.
- **[DoubtDesk #574](https://github.com/knoxiboy/DoubtDesk/pull/574)** · Added a contributor checklist, a student toolkit and separate starting points for students and teachers.
- **[NexaSphere](https://github.com/saksham91108/NexaSphere/compare/main...fix/remove-delete-body-validation)** · Removed a redundant request body check when deleting an activity event.

## Certifications and competitions

| Exam or course | Result |
| --- | ---: |
| Microsoft Azure AI Fundamentals (AI-901) | **900/1000** |
| Microsoft Azure Fundamentals (AZ-900) | **971/1000** |
| NPTEL · Ethics in Engineering Practice | **99%** |

**HackPulse at UEM Jaipur** · Our team placed in the top 10 among more than 100 teams.

## Tools I use

**Backend** · Python, FastAPI, MongoDB, SQL, SQLAlchemy<br>
**Web and mobile** · TypeScript, JavaScript, React, React Native, Expo<br>
**Development and testing** · Git, pytest, Postman, Vite
