# Manual Testing That Still Earns Its Place: Techniques, Test Design, and the AI Shift

Software testing has a reputation problem. People outside the craft imagine someone clicking the same button fifty times and calling it a day. Anyone who has actually tested a release knows that the job is closer to investigation than repetition. You form a model of how a product should behave, look for the places where that model is likely to break, and then design checks that expose the gap. Manual testing is the part of that work where a person makes the judgement calls.

Automation is not replacing that judgement. It is changing where the judgement is needed. In this post I want to walk through the manual techniques that still carry weight, look closely at two test-design methods that every tester should know, and then talk honestly about what AI does and does not change.

## Common Manual Testing Techniques

Manual testing covers a wide family of approaches. The names matter less than knowing when each one is useful.

**Black-box testing** treats the application as a closed system. You work from requirements, user stories and expected behaviour without reading the source code. This is the view most users have, which makes it valuable: if the product behaves badly through the interface, the internal design does not matter much to the person filing the bug. Black-box techniques include equivalence partitioning, boundary value analysis and decision tables, all of which help you choose a small set of tests that covers a large space.

**White-box testing** goes in the opposite direction. The tester can see the code, the branches, the database calls and the internal logic, and uses that knowledge to design tests that hit specific paths. Developers often do this at unit level, but a tester who can read code can spot unhandled branches, risky assumptions and error paths that never appear in the happy-flow requirements. It is especially useful for security checks and for complex business rules where the UI hides a lot of logic.

**Exploratory testing** is simultaneous learning, test design and execution. Instead of following a fixed script, the tester explores the product with a clear charter, takes notes, follows surprises and changes direction based on what the software reveals. Good exploratory testing is not random clicking. It is disciplined curiosity: you keep a time box, record what you tried, and turn interesting findings into repeatable checks. This is where experienced testers often find the bugs that scripted tests miss, because they notice something odd and chase it.

**Ad-hoc testing** is the informal cousin of exploratory testing. There is no charter, no documentation and no particular plan; someone pokes at the product to see what happens. It can be useful for a quick sanity check or for gathering early feedback on a prototype, but it is hard to measure and easy to repeat by accident. I treat ad-hoc testing as a supplement, not a strategy.

**Smoke testing** is a shallow check that the build is stable enough for deeper testing. Can the application start? Can a user log in? Does the main screen load? If the smoke test fails, there is little point running the full regression suite. It saves time and gives the team a fast signal after a new deployment.

**Sanity testing** is narrower. After a small fix, a tester checks the affected area and its immediate neighbours to confirm that the change behaves as expected. The line between smoke and sanity is blurry in practice: smoke asks "is this build testable?", sanity asks "does this particular change make sense?".

**Regression testing** checks that existing behaviour still works after a change. This is the area where automation earns its keep, because regression suites grow large and repetitive. Manual regression still matters for flows that are hard to automate or where visual and usability judgement is involved, but the bulk of repeatable checks should eventually move into a pipeline.

**Usability testing** looks at whether real people can use the product comfortably. Can they find the next step? Do error messages make sense? Is the layout confusing on a small screen? A tester can catch obvious problems, but usability testing is strongest when actual users try realistic tasks while someone observes. Manual testing has a natural advantage here because empathy and confusion are hard to script.

**Acceptance testing** asks whether the product meets the agreed business need. It may be done by the QA team, by business stakeholders, or through user acceptance testing in a staging environment. The question is not "does the button work?" but "is this the right behaviour for the business?".

Most real projects mix these approaches. A new feature might start with acceptance criteria, get black-box test design, receive exploratory testing from a curious tester, and then join the regression suite. The technique should follow the risk, not the other way around.

## Boundary Value Analysis

Boundary value analysis (BVA) is a black-box technique that focuses on the edges of input ranges. The idea is simple: if a field accepts values from 18 to 60, the most interesting values are not 35 or 42. They are 17, 18, 19, 59, 60 and 61.

Why do defects cluster at boundaries? Because boundaries are where code makes decisions. A developer writes a condition such as `age >= 18 and age <= 60`, and an off-by-one mistake turns one of those comparisons into the wrong operator. The middle of the range exercises the same branch over and over. The edge exercises the exact place where the branch changes. Boundaries also expose problems with data types, truncation, rounding, empty values, and validation that happens in one layer but not another.

The classic BVA approach divides the input space into partitions and then tests the values around each partition's edge. For an age field that accepts 18 to 60 inclusive:

- Invalid partition below the range: 17 and lower.
- Valid partition inside the range: 18 to 60.
- Invalid partition above the range: 61 and higher.

A practical test set is:

| Test value | Expected result | Why this value |
|---|---|---|
| 17 | Rejected | Just below the lower boundary |
| 18 | Accepted | Lower boundary |
| 19 | Accepted | Just inside the lower boundary |
| 59 | Accepted | Just inside the upper boundary |
| 60 | Accepted | Upper boundary |
| 61 | Rejected | Just above the upper boundary |

If the requirement is "between 18 and 60" and the team means exclusive boundaries, the expected results change. That ambiguity is itself worth raising during test design. I have seen more than one bug report turn into a requirements conversation because nobody agreed whether "between" included the endpoints.

BVA is cheap and effective, but it is not a replacement for thinking about the whole input. An age field also needs tests for empty input, letters, decimals, leading spaces, very long strings, and values like `018`. Boundary analysis tells you where to look first, not everything you need to look at.

## Decision Table Testing

Decision table testing is a technique for business rules with several conditions. When the behaviour depends on a combination of inputs, a decision table lays out every relevant combination and the action the system should take. It is especially useful for login rules, discount policies, insurance calculations and permission models.

A decision table has two parts: conditions and actions. Each column is a rule. Each row under the conditions shows whether that condition is true or false, and the action rows show what should happen. The table forces you to notice combinations that the requirements forgot to mention.

Take a login form with these rules:

- The username and password fields must both be filled.
- The credentials must match an account.
- The account must be active.
- If the account is locked, the user sees a locked message even when the password is correct.

A compact decision table looks like this:

| Condition / Action | R1 | R2 | R3 | R4 | R5 |
|---|---|---|---|---|---|
| Username and password entered? | No | Yes | Yes | Yes | Yes |
| Credentials valid? | – | No | Yes | Yes | Yes |
| Account active? | – | – | No | Yes | Yes |
| Account locked? | – | – | – | Yes | No |
| Show "fill in all fields" | X |  |  |  |  |
| Show "invalid credentials" |  | X |  |  |  |
| Show "account inactive" |  |  | X |  |  |
| Show "account locked" |  |  |  | X |  |
| Log the user in |  |  |  |  | X |

The dashes mean "don't care" for that rule. The table makes the gaps visible. What happens if the user enters valid credentials for a locked account that is also inactive? The business has to decide which message wins. A decision table turns that from an argument during testing into a question during refinement.

Decision tables also help with test coverage. Each column becomes at least one test case. For combinations with many conditions, you can collapse rules where the outcome is the same, or use a pairwise approach to keep the table manageable. The goal is not to enumerate every possible input value; it is to cover every meaningful combination of conditions.

## The Future of Manual Testing in the Age of AI

AI is already changing the day-to-day work of testing. Tools can generate test cases from requirements, suggest edge cases, write boilerplate automation, analyse failure logs, and in some setups repair broken selectors when the UI changes. Those are real gains, and teams should use them. The mistake is to assume that faster test generation means less need for testers.

The tasks that AI and automation handle well are the repeatable ones: regression checks, data setup, cross-browser runs, API contract checks, visual comparisons, and the first pass over large log files. These tasks benefit from speed and consistency. A human running the same 400-step regression suite for the fifth time is not adding much value; a pipeline that runs it in minutes is.

The tasks that still need a person are different in kind. Someone has to decide what matters. A requirement can be technically satisfied and still be a bad experience. An AI can tell you that the button exists and responds; it cannot easily tell you that the flow feels confusing, that the error message blames the user, or that the page is inaccessible to someone using a screen reader. Exploratory testing, usability judgement, risk assessment and domain context remain human strengths. The tester is often the only person in the delivery process who looks at the product from the user's side while also understanding the technical constraints.

AI-assisted testing also creates new risks. Generated tests can be plausible but shallow. A model may produce a long list of cases that all hit the same happy path. Automated tools can inherit the same blind spots as the requirements they were given. Someone still has to review coverage, challenge assumptions and decide whether the tests are testing the right thing.

For testers who want to stay relevant, the useful skills are a mix of old and new. Critical thinking and test design remain the foundation. Domain knowledge makes you harder to replace than someone who only knows how to click through a script. Automation literacy, including Python, APIs, Git and CI, lets you turn repetitive checks into reliable pipelines. Understanding how to use AI tools without trusting them blindly is becoming part of the job. So is communication: a clear bug report, a well-argued risk assessment and a calm conversation about release readiness are still what move a project forward.

## Conclusion

Manual testing is not the opposite of automation. It is the part of testing where people decide what deserves attention. Techniques like black-box testing, exploratory testing, smoke checks, regression and acceptance testing each answer a different question. Boundary value analysis and decision tables give structure to the places where requirements are most likely to be vague. AI will take over more of the repetitive work, and that is a good thing, but it will not replace the tester who can reason about risk, context and user experience. The testers who thrive will be the ones who combine curiosity with technical fluency and use every tool, including AI, with a clear idea of what they are trying to learn.
