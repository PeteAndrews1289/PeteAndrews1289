# Hi, I'm Peter Andrews Jr.

**I build AI agents, mobile apps and security tools, then test whether they do what they claim.**

I'm the lead iOS developer of [MyFitPlate](https://apps.apple.com/us/app/myfitplate-macro-tracker/id6740922831), a nutrition and training app on the App Store. I have a master's in cyber and information security, and I'm first author of an IEEE paper on mobile app privacy.

[LinkedIn](https://www.linkedin.com/in/petertandrewsjr) · [App Store](https://apps.apple.com/us/app/myfitplate-macro-tracker/id6740922831) · [IEEE paper](https://doi.org/10.1109/SoutheastCon63549.2026.11476248)

**Open to roles in applied AI, iOS, and application and mobile security.**

## Featured work

<table>
<tr>
<td width="50%"><a href="https://github.com/PeteAndrews1289/MyFitPlate"><img src="assets/myfitplate.png" alt="MyFitPlate: iPhone and Apple Watch app for nutrition, training and recovery. Version 2.4 is live on the App Store."></a></td>
<td width="50%"><a href="https://github.com/PeteAndrews1289/bracket-team"><img src="assets/bracket-team.png" alt="Bracket Team: seven AI agent roles turn a request into a tested web app, with a person approving each stage."></a></td>
</tr>
<tr>
<td><a href="https://github.com/PeteAndrews1289/llm-security-gateway"><img src="assets/llm-gateway.png" alt="LLM Security Gateway: 2,700 trials. The gateway cut the leak rate from 10% to 1% on gpt-3.5-turbo."></a></td>
<td><a href="https://github.com/PeteAndrews1289/sentinel-detection-validation-lab"><img src="assets/sentinel.png" alt="Sentinel Validation Lab: six detections tested in Microsoft Sentinel, with each alert traced to its source event."></a></td>
</tr>
<tr>
<td><a href="https://github.com/PeteAndrews1289/AegisOps"><img src="assets/aegisops.png" alt="AegisOps: a local AI agent that investigates incidents, with code checking its evidence. 79 tests."></a></td>
<td><a href="https://github.com/PeteAndrews1289/honeypot-siem-project"><img src="assets/honeypot.png" alt="Honeypot SIEM: 952,393 events from 4,624 sources, analyzed in Splunk."></a></td>
</tr>
</table>

## Things I found out

- **A stronger model can matter as much as a security filter.** gpt-3.5-turbo with my gateway leaked as rarely as gpt-4o-mini without it: about 1% of the time. [See the results](https://github.com/PeteAndrews1289/llm-security-gateway/blob/main/evaluation/RESULTS.md)
- **More agents aren't automatically better.** On three clear tasks, one agent matched my whole team's test scores for about a fifth of the cost. The stops for human approval mattered most. [See the comparison](https://github.com/PeteAndrews1289/bracket-team#results)
- **"Action completed" isn't proof.** A Slack message said a cloud role had been locked down, but the logs showed AWS had refused. I redesigned the workflow to check before it reports success. [Read the case study](https://github.com/PeteAndrews1289/aws-automated-soar-playbook)

## More projects

| Area | Project | What it is |
| --- | --- | --- |
| **AI** | [Study Plan](https://github.com/PeteAndrews1289/study-plan) | A Codex skill that builds a study workbook and picks the next exercise from how you did on the last one |
| | [Pokémon Red Completion Agent](https://github.com/PeteAndrews1289/pokemon-red-completion-agent) | A local player that has reached the Hall of Fame with no language model calls, though its runs still needed outside help |
| | [AI Local](https://github.com/PeteAndrews1289/ai-local) | Letting local AI models work on files without trusting either |
| | [Dungeon Apprentice](https://github.com/PeteAndrews1289/dungeon-apprentice) | A reinforcement learning study, and the [Godot game](https://github.com/PeteAndrews1289/dungeon-apprentice-game) it led to |
| **App security** | [Mobile Audit](https://github.com/PeteAndrews1289/mobile-audit) | An iPhone app and scanner for researching app privacy and security |
| | [AWS DevSecOps Pipeline](https://github.com/PeteAndrews1289/aws-devsecops-pipeline) | A vulnerable app beside its fixed version, with security checks that block bad changes |
| **Cloud and detection** | [AegisSOAR](https://github.com/PeteAndrews1289/aws-automated-soar-playbook) | Human-approved incident response on AWS |
| | [Detection Engineering Lab](https://github.com/PeteAndrews1289/detection-engineering-lab) | AWS and Windows detections with automated tests |

## Research and credentials

**First author**, "A Security and Privacy Assessment of Mobile Ride-Sharing Applications," IEEE SoutheastCon 2026. [Read the paper](https://doi.org/10.1109/SoutheastCon63549.2026.11476248)

**M.S. Cyber and Information Security**, St. John's University · **B.S. Physics**

**Certifications:** CompTIA Security+ · CompTIA SecAI+ · AWS Cloud Practitioner · AWS AI Practitioner · Splunk Core Certified Power User · HTB CJCA

**Tools:** Python · Swift · TypeScript · AWS · Terraform · Microsoft Sentinel · Splunk · Firebase · Claude Agent SDK

<sub>I use AI coding tools in much of this work. The cloud labs and honeypot were taken down after I collected the results.</sub>
