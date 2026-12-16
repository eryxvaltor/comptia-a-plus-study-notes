## Troubleshooting Methodology

A systematic framework for identifying what is causing system symptoms and resolving issues. While shown as a linear list, it works best as a flexible, dynamic process where you can step backward, undo test changes, and adapt as you gather more evidence.

- Science and art: once you know what is wrong, the science tells you what steps fix it; the art comes from practice and experience over time
- Structured direction: gives a clear path instead of diving in headfirst and randomly changing settings until something works

## CompTIA General Troubleshooting Methodology

| Step | Details |
|---|---|
| 1. Identify the problem | Find what is causing the symptoms using error messages, system behavior, logs, recent changes, and user input; back up data before making risky changes |
| 2. Establish a theory of probable cause | Think of possible causes, logically eliminate improbable ones, and question obvious basics |
| 3. Test the theory to determine cause | Test one change at a time without making the problem worse; undo any test changes if a theory fails; escalate if beyond your capability and follow up |
| 4. Establish a plan of action to resolve the problem and implement the solution | Choose between repairing, replacing, or a workaround based on time, cost, impact, authorization, and user needs; run disruptive changes after hours when needed |
| 5. Verify full system functionality and implement a preventative measure | Test the system the way a user actually uses it to catch remaining faults, and apply a preventative measure when possible without causing new issues |
| 6. Document findings, actions, and outcomes | Record the fault, steps taken, final fix, and lessons learned in a ticketing system, knowledge base, or personal notes |

## 1. Identify the Problem

Symptoms tell you something is wrong; the problem is the root cause behind those symptoms.

- Error messages and codes: note exact error messages on screen; combine generic codes with context (operating system, software, active conditions) when searching
- System behavior: observe how the machine operates and watch for abnormal behavior or performance
- System logs: check operating system logs (Windows and Linux logs covered later in the course)
- Recent changes: check change management records or recent support history; ask if anyone worked on the machine or changed settings recently
- User insight: users know how the system normally behaves even without technical vocabulary; ask them to explain and demonstrate the problem
- Non-accusatory wording: avoid asking "what did you do?" or "what did you do wrong?" (makes users defensive); ask "what did the computer do while you were working?"
- Backups: always back up important data before troubleshooting whenever there is even a small chance of data loss

## 2. Establish a Theory of Probable Cause

Focus on probable causes rather than guessing blindly.

- Eliminate improbable causes: example—lightning striking the building could fry a computer, but if there have been no recent thunderstorms, that is much less likely
- Inspect and recreate: check for physical damage or unusual noises, and try to recreate the problem
- Research effectively: check vendor documentation and troubleshooting records; use specific error codes and symptoms when searching online rather than vague terms like "how do I fix a computer"
- Ask coworkers: experienced colleagues may have already seen and solved the exact same issue
- Never overlook basics: check whether the device is turned on and cables are plugged in properly
- Phone support cable check: tell users over the phone to make sure cables are properly seated—users often just look at a cable and miss a loose connection
- Escalation verification: do not assume a previous technician already checked the basics; double-check tactfully without insulting coworkers

## 3. Test the Theory

Test systematically so you know what actually works without introducing new issues.

- Test one thing at a time: avoid changing multiple things at once, and try to foresee and avoid actions that could make the problem worse
- Undo failed changes: revert any changes from a failed theory before trying the next idea so you know what fixed it and avoid leaving behind changes that break something later
- Organizational needs: IT supports operations; if a textbook fix takes too much time or money and keeps users down too long, escalate or choose a practical path
- Escalate and follow up: escalate issues beyond your capability to higher tiers, and follow up afterward because you remain the user's primary point of contact

## 4. Establish a Plan of Action and Implement the Solution

At the A+ level, testing, planning, and implementing often happen quickly in one go. Larger network or server issues may still run partially and need after-hours maintenance to avoid disrupting users.

| Plan Type | Details |
|---|---|
| Repair | Fix the existing faulty hardware or software component |
| Replace | Swap out the faulty part or device with a working one |
| Workaround | Provide an alternative way to keep working when an immediate permanent fix is not possible |

### Plan Selection Factors

- Time: how long it takes to implement the solution
- Cost: financial cost of the plan
- Impact: potential impact on the system, other users, or other systems
- Authorization: whether approval is needed, especially when spending employer money
- Operational urgency: whether the user can wait or needs it sorted out right away

## 5. Verify Full System Functionality and Preventative Measures

- Test like a user: use appropriate tools and test the system as a user actually uses it rather than relying only on hardware self-tests
- Printer example: do not just press the printer's physical test-page button (which only tests the printer mechanically); open a user application on a computer and print a test document to verify the full workflow
- Preventative measures: implement safeguards when possible without causing other issues; accept that some recurring issues cannot be prevented

## 6. Document Findings, Actions, and Outcomes

- Ticketing system: logs faults with a reference number so everyone can track status, history, and follow-ups
- Knowledge base: turns ticket information into a searchable workplace resource; searching internal records first is often faster and more relevant than searching the web
- Personal notes: record rare or tricky fixes for your own future reference so you remember exact steps later
- Job security reality: someone only following written steps cannot troubleshoot brand-new problems the way you can, and healthy workplaces value shared knowledge as teamwork
