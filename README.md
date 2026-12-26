# Yasir Nadaf

I study Information Technology at Alliance University in Bengaluru. I build AI and security tools around a question I keep running into. **When should software act on its own, and when should it ask first?**

[LinkedIn](https://www.linkedin.com/in/yasir-nadaf/) · [Watch a simulated AWS incident in 14 seconds](https://www.linkedin.com/feed/update/urn:li:activity:7541213514213015555/)

## Night Warden

Disabling a compromised AWS key can stop an intruder. It can also take a service offline.

I lead the Night Warden team and develop our incident response software for Indian startups using AWS. My work includes the incident API, automated investigation and report drafts. We're building the agent to disable compromised keys, trace which resources they accessed and prepare reports for a person to review. [See the code](https://github.com/ya5ir-dev/night-warden).

![Night Warden dashboard showing a simulated incident with illustrative data](Night-Warden.png)

## Projects with code

| | |
| --- | --- |
| <a href="https://github.com/ya5ir-dev/signershield"><img src="SignerShield.png" width="340" alt="SignerShield: a risky request is scheduled, waits, and one owner's veto blocks it"></a> | **[SignerShield](https://github.com/ya5ir-dev/signershield)**<br>A Solidity guard for Safe multisig wallets on test networks. Routine transactions go through immediately. Any one owner can veto a high-risk transaction during the waiting period. |
| <a href="https://github.com/ya5ir-dev/CHASE"><img src="CHASE.png" width="340" alt="CHASE: a blue cockpit window with an example conversation"></a> | **[CHASE](https://github.com/ya5ir-dev/CHASE)**<br>A voice assistant that runs on your own PC, based on Mark LV by FatihMakes. Say "Hey Chase" and it opens apps, manages files and reads the screen, and asks before risky steps. |
| <a href="https://github.com/ya5ir-dev/ReFound"><img src="ReFound.png" width="340" alt="ReFound: search and filters above cards for failed startups"></a> | **[ReFound](https://github.com/ya5ir-dev/ReFound)**<br>A searchable library of 312 failed startups. It covers what they built, why they failed and the opportunity left behind. |

## Prototypes and experiments

The code for these isn't public. Select a picture to see it full size.

| | |
| --- | --- |
| <a href="qscan.png"><img src="qscan.png" width="340" alt="qscan results for a made-up bank: a readiness score of 8 out of 100, findings by risk and a roadmap"></a> | **qscan**<br>A quantum-readiness scanner. It checks TLS endpoints, certificates and source files for cryptography that is already broken or that a quantum computer could break, then writes a readiness report and a list of the cryptography in use (CycloneDX CBOM). The picture uses sample files. |
| <a href="ScamScore.png"><img src="ScamScore.png" width="340" alt="ScamScore: upload a message, review it with Gemini, explain the warning signs"></a> | **ScamScore**<br>A tool that uses Gemini to review suspicious messages and screenshots, explain the warning signs in several languages and suggest next steps. |
| <a href="VOICE.png"><img src="VOICE.png" width="340" alt="V.O.I.C.E.: check the voice, follow the request, weigh both"></a> | **V.O.I.C.E.**<br>Explores spotting phone impersonation by combining signs of synthetic speech with what the caller asks the listener to do. |
| <a href="WiFiDo.png"><img src="WiFiDo.png" width="340" alt="WiFiDo: replay recorded traffic, group it into two-second windows, show the visible devices"></a> | **WiFiDo**<br>Replays recorded network traffic in two-second windows to show which devices are visible. |
| <a href="SplitSight.png"><img src="SplitSight.png" width="340" alt="SplitSight: two sheets of noise reveal a drawing when they overlap"></a> | **SplitSight**<br>A visual secret sharing demo. Two sheets of noise reveal a drawing when you overlay them. |
| <a href="AEGIS.png"><img src="AEGIS.png" width="340" alt="AEGIS: planned workbench for testing detection rules against recorded events"></a> | **AEGIS**<br>My specifications for a Windows workbench that replays recorded events against different detection rules to distinguish missed detections from missing logs. |

**Tools I use** · Python, TypeScript, React, Next.js, PostgreSQL, AWS Lambda, Solidity, Foundry, Gemini and llama.cpp
