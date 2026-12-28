# What Does an IT Specialist Do?
## Role of an IT Specialist

|Responsibility|Details|
|---|---|
|Managing computer systems|Small or large environments. Give users machines that meet their specs, keep machines up to date, keep them secure.|
|Managing network systems|Install and configure cables, switches, routers, firewalls. Create VLANs, configure subnetting. Maintain and troubleshoot the network.|
|Resolving hardware and software issues|Needs knowledge of the troubleshooting methodology plus experience.|
|Establishing computer networks|Physical cabling and digital configuration. Set IP addresses, create wireless networks (SSIDs, wireless passwords, MAC filtering).|
|Helping people|Support employees and customers. Often the hardest part of the job.|

### Managing Computer Systems

- Small environment: SOHO (small office/home office), for example 5 to 20 machines.
- Medium or large environment: hundreds or thousands of computers, usually with many technicians.
- In large environments, technicians cannot go to each machine. Management software is used instead, for example Microsoft Intune and Microsoft Configuration Manager.

Management software lets an administrator:

- See devices, specs, operating system build and edition, installed software, updates, drivers and security settings.
- Install or uninstall software, updates and drivers.
- Enforce security requirements: BitLocker encryption, strong long passwords, location restrictions.

### Resolving Issues

- Experience makes symptoms point to the likely cause quickly, so it is not a guessing game. Similar to a doctor identifying an illness from symptoms.
- Problems can be hardware related or software related.

### Helping People

- Users and customers can be difficult, rude or unreasonable.
- Do not swear or yell at them. Apologize for the inconvenience and work on the fix, even when it is not their fault.
- Customer-facing experience (for example waiter or waitress) is valued because it shows experience with difficult people.

## Skills and Abilities of an IT Specialist

|Skill|Meaning|
|---|---|
|Problem solving|Use the troubleshooting methodology to know which questions to ask, which symptoms to look for, which tools to use and where to start.|
|Communication|Tell the customer what is going on. Never make changes or charge without telling them.|
|Customer service|Professional behavior with difficult customers.|
|Attention to detail|Spot small things that are out of the ordinary.|
|Analytical reasoning|Think like a technician, not like the user. Think logically about what could have caused the problem.|
|Time management|Be on time, give realistic estimates.|
|Collaboration|Work with other technicians and engineers.|
|Creativity|Come up with solutions beyond the standard one.|
|Hardware and software knowledge|Gained through experience over time.|
|Network knowledge|Gained through courses and by shadowing peers.|

### Communication

- Tell the customer, client or employee what is found and what is happening.
- Example: if a technician finds extra problems while servicing something, they should ask before fixing and billing. Fixing and charging without permission is bad communication.
- Give regular updates on open tickets: what has been done, what comes next, and the expected time (ETA).
- Professional communication brings more customers.

### Customer Service

- Apologize for the inconvenience, then work on the problem.
- When a machine is repaired, show the customer it works and have them sign a document stating:
    - what the problem was
    - what was done to fix it
    - that the customer saw it working
- The signed document protects against customers who return later claiming it is broken or that new problems were caused by the repair.

### Attention to Detail

Example: a machine starts fine, runs 10 to 15 minutes, then shuts down on its own. It will not restart for 20 to 30 minutes, then starts again.

- This points to overheating. Safety sensors shut the machine down when it gets too hot, and it only starts again once it has cooled.
- Details can be small things on a motherboard, on the network, or in an event log.

### Analytical Reasoning

Example: the machine worked yesterday afternoon but does not start this morning. Something changed in between.

- Possible causes: an update, a storm causing a power surge or lightning strike that killed the power supply.
- If the user has no useful information: check Event Viewer logs (if the machine still starts). If it will not start, test each part individually, starting with the power supply (the most likely culprit), then the next part, in a logical order.

### Time Management

- Arrive on time or about 10 to 15 minutes early. Not too early, which looks too eager.
- If late, phone the customer or client ahead of time, explain and apologize. People are usually understanding when told why.
- Tell the customer how long a job will take and keep to it. If it will be late, tell them.
- Estimate a longer period than expected, to leave a buffer for unforeseen problems.

### Collaboration

- Technicians usually work in teams on one company's systems (for example, 2 or 3 people on one firewall).
- Nobody knows everything. Know your limits and ask for help when needed.
- Example: an experienced Cisco technician must configure an HP device. A colleague who knows HP does it remotely over the technician's connection, and the technician later helps that colleague with Cisco.

### Creativity

Example: network cables in one section of a building kept going on and off.

- The cables lay over a large power cable. Power cables give off EMI (electromagnetic interference), which corrupts data. Symptoms: connection dropping on and off, large downloads failing.
- Standard fix: replace with cable that is immune (or more resistant) to EMI, such as shielded twisted pair, fiber optic or coaxial cable.
- Creative fix used: wrap the cables in kitchen tin foil and ground it. The interference stopped enough for the problem to go away, at almost no cost.
- Solutions can be physical or digital.

### Hardware, Software and Network Knowledge

- Built by experience in the field. It takes months or years.
- Not remembering everything after the course is normal. It comes back when practicing questions.
- Hardware, software and networking knowledge together make troubleshooting quicker and easier, and look more professional.

## Troubleshooting Methodology

- Heavily tested on the A+ exam. It is part of the 1200 series.
- Six steps. In older versions the exam gave a scenario and asked for the next step, so the order mattered. CompTIA reportedly says the order is no longer required, but the steps and what each entails still are. Learn the order anyway to be safe.
- This is the best-practice methodology.

|Step|Action|
|---|---|
|1|Identify the problem|
|2|Establish a theory of probable cause|
|3|Test the theory to determine the cause|
|4|Establish a plan of action to resolve the problem and implement the solution|
|5|Verify full system functionality (and, if applicable, implement preventive measures)|
|6|Document findings, actions and outcomes|

The example used for every step: a user says their computer will not start.

### Step 1: Identify the Problem

- Ask questions, preferably open-ended ones, and several of them.
- Open-ended: forces more than a one-word answer.
- Closed: answered with yes or no.
- Example: "When did the machine last work correctly?" Answer: yesterday afternoon. Now there is a time frame. Something changed between yesterday afternoon and this morning.
- Check logs (Event Viewer) if the machine still starts. In this case it will not.
- Listen for extra details. Example: the user mentions a storm last night. Possible power surge.

### Step 2: Establish a Theory of Probable Cause

- Theory from the example: a storm caused a power surge that broke the power supply unit (PSU).
- This is not confirmed yet.

### Step 3: Test the Theory

- Replace the suspected part, or connect a known-working one. For a PSU: leave the old one in the case, connect a known-good PSU outside the case to the motherboard, CPU, drive and graphics card, and plug it in.
- If the PC starts, the theory is confirmed. Move to step 4.
- If it does not start, the theory is wrong. Return to step 1 and step 2 (new theory, or ask for more help if needed).

### Step 4: Establish a Plan of Action

- In-house IT: usually replace the part directly and get the user running quickly.
- Store or external company: there are additional costs, so contact the customer first.
- Tell the customer:
    - what the problem is
    - what the solution will be
    - the cost (estimate, preferably accurate)
    - how long it will take
- Get approval before fixing.
- Then implement the solution.

### Step 5: Verify Full System Functionality

- Always test. Never assume it works, even when you have done the fix many times. Bugs and glitches happen.
- Show the customer it works and have them sign for it. The document states the initial problem, the steps taken, the final problem or solution, and that the customer confirmed it works.
- Implement preventive measures if applicable.

### Step 6: Document Findings

- Record the problem, the actions taken and the outcome.
- Some companies require it. Others do not, but it still helps.
- Benefits:
    - If the same unusual problem appears months later, the notes give the exact issue and solution, so it is fixed faster.
    - Helps find where things went wrong.
    - Useful for interns and learnership programs for research.
    - Looks more professional.

