## Role of an IT Specialist

### Managing Computer Systems

| Environment                            | Details                                                                                                                                                                                  |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Small (SOHO, small office home office) | About 5 to 20 machines; give users machines that meet the specs they need; keep machines up to date and secure                                                                           |
| Medium or large                        | Hundreds or thousands of computers, usually with many technicians; too many to do manually, so management software is used (examples: Microsoft Intune, Microsoft Configuration Manager) |

What management software lets you do:

- See which devices people have, their specs, operating system build and edition
- See installed software, updates, drivers, and security
- Install or uninstall software, updates, and drivers
- Enforce security requirements: BitLocker encryption, strong long complicated passwords, geographic location

### Managing Network Systems

- Install physical network cables, switches, routers, and firewalls
- Manage and configure routers, switches, and firewalls
- Create VLANs and configure subnetting (covered later in the course)
- Set up and maintain physical and digital networks, and troubleshoot them when something goes wrong

### Resolving Hardware and Software Issues

Requires knowing the troubleshooting methodology plus experience. Experience gives you a good idea where to start as soon as the user describes symptoms, the way a doctor often knows what's wrong from the symptoms. Think of yourself as a computer doctor.

### Establishing Computer Networks

- Installing cables, switches, and routers, plus digital configuration
- VLANs and subnetting
- Setting IP addresses on machines or devices
- Wireless networks: set up SSIDs, wireless passwords, possibly MAC filtering

### Helping Employees and Customers

Sounds easy but is one of the hardest parts. You will deal with difficult, unreasonable, or rude users and customers. You can't swear or yell at them, so often all you can do is apologize. Experience with difficult customers (example: waiter or waitress) is a useful skill.

---

## Skills and Abilities

| Skill | Details |
|---|---|
| Problem solving | Use the troubleshooting methodology; know what questions to ask, symptoms to look for, tools to use, where to start, and what to avoid |
| Communication | Tell the customer, client, or employee what is going on |
| Customer service | Professionalism, apologizing for inconvenience, handling difficult customers |
| Attention to detail | Spot small things out of the ordinary that others miss |
| Analytical reasoning | Think like a technician, not like the customer; think logically about what could have caused something |
| Time management | Be on time, give realistic estimates |
| Collaboration | Work with other technicians, engineers, and colleagues |
| Creativity | Come up with ideas to solve problems |
| Hardware and software knowledge | Gained through experience |
| Network knowledge | Gained through courses and shadowing peers |

### Communication

- Car dealership analogy: a good dealer phones you while the car is on the lift to ask permission before fixing extra things, instead of billing you afterward
- Same in IT: tell the customer what you found before doing extra work
- Update customers on open tickets: what has been done, what comes next, expected ETA (example: calling each customer the next morning)
- Good communication looks professional and brings more customers

### Customer Service

- Apologize for the inconvenience, even when it isn't your fault
- A repeat visit for the same issue may be user error; you can't yell or insult the customer
- Get a signed document when a repair is done: what was wrong, what was done to fix it, and that the customer saw it working
- The document protects you if the customer later claims it is broken again or that something else broke after you worked on it

### Attention to Detail

Example: a machine runs about 10 to 15 minutes, shuts down on its own, won't start again right away, but starts after 20 to 30 minutes of rest. This is an overheating issue. Safety sensors shut the machine down when it gets too hot to avoid damage, and it won't start until it cools (cars do the same with engines).

### Analytical Reasoning

Example: a machine worked yesterday afternoon but won't start this morning, so something happened in between.

- Check for updates
- Ask about a storm: lightning strike or power surge may have killed the power supply
- If the machine still starts, check the logs in Event Viewer
- If it won't start, test each part individually, starting with the power supply (most likely culprit), then the next part, in logical order

### Time Management

- Arrive on time or about 5 to 15 minutes early (too early looks too eager)
- If you will be late, phone the customer or client, apologize, and explain why (example: accident on the freeway); people are often gracious about it
- Tell the customer how long a job will take and try to keep to it
- If you see you won't finish on time, tell them as soon as you know
- Quote a longer time than you expect (example: say 2 hours for a 1 hour job) so unforeseen problems don't leave you without a buffer

### Collaboration

- You are not a lone wolf; you'll work with other IT people, possibly several on the same system (example: a company firewall)
- Nobody knows everything; know your limits and ask for help
- Example: a technician with Cisco experience gets help configuring an HP device from a colleague, and later returns the favor on a Cisco device
- Share and exchange skills and information

### Creativity

Example: five users in one section kept losing network connection, on and off. Their network cables lay over a very large power cable.

- Power cables give off EMI (electromagnetic interference), which corrupts the data
- Proper fix: swap in cable that resists EMI (shielded twisted pair, fiber optic, coaxial); covered later in the course
- Creative fix used: wrap the cables in kitchen tin foil for a couple of meters and ground it, which stopped the problem without charging for new cable and labor

### Hardware, Software, and Network Knowledge

- Gained through time and experience: Rome was not built in a day
- Forgetting most of the course content afterward is normal; practice questions bring it back
- Network knowledge comes from courses (Network+, Cisco) and from shadowing peers
- Knowing hardware, software, and networking lets you troubleshoot quicker and look more professional

---

## Troubleshooting Methodology

A long-standing exam topic that is still in the 1200 series. It has six steps. CompTIA reportedly says you no longer need to know the order, but this is unconfirmed, so learn the six steps, what each involves, and the order, to be safe.

Example scenario used: "my computer does not want to start."

| Step | Details |
|---|---|
| 1. Identify the problem | Ask open-ended questions (force more than a one-word answer, unlike closed yes/no questions); establish a timeline (example: worked yesterday afternoon, not this morning); listen for extra clues (example: a storm last night suggests a power surge); if the machine still logs in, check Event Viewer logs |
| 2. Establish a theory of probable cause | Example: lightning or a power surge broke the power supply |
| 3. Test the theory | Swap in a known working power supply, or connect a spare one outside the case to the motherboard, CPU, hard drive, and graphics card; if the PC starts, theory confirmed; if not, go back to steps 1 and 2 |
| 4. Establish a plan of action | Contact the customer, client, or user; explain the problem and the solution, give a cost estimate and a time estimate; get the green light, then fix it |
| 5. Verify full system functionality | Always test after fixing, even if you've done it a hundred times; show the customer it works; have them sign a document with the initial problem, steps taken, final solution, and confirmation it works |
| 6. Document findings | Not all companies require it; record findings and solutions for rare or weird problems in your own notes |
