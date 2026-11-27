<div align="center">

```
 █████╗ ██╗     ███╗   ███╗ █████╗ ███╗   ██╗
██╔══██╗██║     ████╗ ████║██╔══██╗████╗  ██║
███████║██║     ██╔████╔██║███████║██╔██╗ ██║
██╔══██║██║     ██║╚██╔╝██║██╔══██║██║╚██╗██║
██║  ██║███████╗██║ ╚═╝ ██║██║  ██║██║ ╚████║
╚═╝  ╚═╝╚══════╝╚═╝     ╚═╝╚═╝  ╚═╝╚═╝  ╚═══╝
```

### OT/ICS Security for Oil, Gas & Process Industries · Post-Quantum Cryptography · Founder

**Jubail, Saudi Arabia** · CS @ KSIT (VTU), graduating Sep 2027 · Designated Partner, DVLN Solutions LLP

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&size=15&pause=1000&color=00FF9C&center=true&vCenter=true&width=600&lines=Securing+emergency+shutdown+systems;IEC+61511+%C2%B7+IEC+62443+%C2%B7+TRITON-class+threats;ML-KEM-768+%C2%B7+ML-DSA-65+%C2%B7+AES-256-GCM;Open+to+OT+security+roles+in+Saudi+Arabia)](https://git.io/typing-svg)

</div>

---

## ⚡ Who I Am

I build security for **the systems where a breach doesn't leak data, it moves a
valve**: safety instrumented systems, emergency shutdown (ESD) logic and the
networks that carry them. I've also shipped software that real people use every day.

- **OT / ICS security**: SIS / ESD design, TRITON-class threat models, fail-safe
  and watchdog design, IEC 61511 and IEC 62443 concepts
- **Applied post-quantum crypto**: ML-KEM and ML-DSA (NIST FIPS 203/204) running
  on embedded field devices (ESP32)
- **GRC**: ISO/IEC 27001, NCA ECC, NIST CSF, mapping evidence to controls
- **LLM security**: prompt-injection evaluation and the guardrails that stop it

📍 Based in Jubail. **Open to OT/ICS security, GRC and security engineering
internships and graduate roles in Saudi Arabia**: oil & gas, petrochemical,
utilities and industrial automation.

---

## 🏭 Featured: SIS-01, a post-quantum safety instrumented system

### [**quantum-resistant-encryption**](https://github.com/4lmxn/quantum-resistant-encryption) · `Python` · `C` · `ESP32` · `Arduino`

> *A working emergency-shutdown system for a process plant, protected end to end
> with post-quantum cryptography, and attackable live from the dashboard.*

It is modelled on the **2017 TRITON/TRISIS** attack on a Saudi petrochemical
plant's Triconex safety controllers. The design question is not *"can an
eavesdropper read this"* but *"what happens when someone is already inside?"*

<p align="center">
  <img src="assets/sis01-dashboard.png" alt="SIS-01 dashboard after all 20 attacks: plant shut down and latched, valve XV-101 closed, 15 blocked and 0 got through" width="860">
  <br><sub>After running all 20 attacks: 15 blocked, 0 got through. The forged 250 °C reading was ignored, and the valve closed and latched.</sub>
</p>

```
 TT-101 sensor ──┐                          ┌── shutdown valve XV-101
 (ESP32 + K-type │  ML-KEM-768 + ML-DSA-65  │  (dead-man watchdog:
  thermocouple)  ▼  + AES-256-GCM per link  ▲   6 s silence ⇒ close)
      ┌──────────────────────────────────────┐
      │  logic solver: latching trip,        │◀── operator console (ML-DSA signed)
      │  signed heartbeat every 2 s,         │
      │  bounded setpoint policy             │──▶ dashboard (PIN-gated, holds no key)
      └──────────────────────────────────────┘
                       ▲
                  attacker (20 live scenarios)
```

**How it behaves like a real SIS, not a thermostat**

- **Trips latch.** Only a signed operator reset clears them. A plant that has
  cooled down has not proved the fault is gone.
- **Losing the network closes the valve.** The actuator runs its own dead-man
  watchdog, so cutting the cable *performs* the shutdown. TRITON tried to do the
  exact opposite.
- **A valid signature isn't enough.** A correctly signed request for an
  11,100 °C setpoint is refused, just like an unsigned one. Authentication
  (IEC 62443) and safety validity (IEC 61511) are two separate gates.
- **Time-boxed, logged bypass.** Maintenance override is signed, logged and
  auto-expires, and the trip logic re-arms when it does.
- **The crypto is designed to fit the field device.** ML-KEM-768 + ML-DSA-65
  compile for the ESP32 at **287 KB (21% of flash), 11% RAM**.

**20 attacks you can run against the live system** (one click runs them all and keeps score)

| Attack | Based on | Result |
|---|---|---|
| Silence the safety function | TRITON, 2017 | valve trips itself |
| Forge with a leaked key | 19-day rig shutdown | forged reading ignored |
| Insider setpoint move | Oldsmar water plant, 2021 | clamp refuses a signed absurd value |
| Rogue node | Aliquippa, 2023 | duplicate identity refused |
| Replay a captured command | Medtronic, 2019 | single-use nonce refuses it |
| Forged command injection | — | GCM tag rejects it before XV-101 moves |
| Replay, nonce reuse, stale command, key downgrade | freshness & session gaps | refused |
| Malformed / oversized packets | bad input | rejected |
| Unsigned control path, solver or valve offline | fail-safe behaviour | fails to the safe state |
| Shor / lattice / harvest-now / Grover | forward-looking | why the keys are post-quantum |

**Engineering evidence:** 76 automated tests (crypto, latching trip, operator
auth, replay, watchdog, C↔Python interop) · [threat model](https://github.com/4lmxn/quantum-resistant-encryption/blob/feat/sis-01-emergency-shutdown/docs/THREAT_MODEL.md) ·
[safety model](https://github.com/4lmxn/quantum-resistant-encryption/blob/feat/sis-01-emergency-shutdown/docs/SAFETY_MODEL.md) · [IEC 61511 / 62443 concept mapping](https://github.com/4lmxn/quantum-resistant-encryption/blob/feat/sis-01-emergency-shutdown/docs/STANDARDS_MAPPING.md)
(a vocabulary bridge, not a certification claim) · research paper in progress ·
team project, I'm the lead engineer.

---

## 🔨 Active Projects

### [**Al Fitrah Islamic Pre-School**](https://www.alfitrahsarjapura.in) · 🟢 Live · `Next.js` · `Firebase` · `TypeScript`

> *Website, admissions pipeline and school-management system for a Bengaluru pre-school*

- **Public site + admissions:** enquiries and applications land in a lead pipeline
  with automated daily follow-up digests
- **Admin:** students, attendance with trends, fee structures and receipts,
  content CMS, job openings, staff access and an audit log
- **Parent portal:** a sign-in for each student, with documents, receipts and resources
- **Run like production:** Firestore security rules, scheduled payment
  reconciliation, weekly Firestore backups, CI with unit, emulator and
  Playwright end-to-end tests

### **Funki Network** · 🟢 Live · `Cloudflare Workers` · `D1 (SQLite)` · `React` · `TypeScript`

> *Workforce-operations platform for Funki Monkey, my event-staffing company in Bengaluru*

- **Ops dashboard** behind Cloudflare Access (zero-trust SSO): crew database,
  events and staffing, sales pipeline, and network analytics
- **Role-based access control** with six staff roles, per-route policy, contact
  redaction and an audit trail of every staff write
- **Crew portal** ([crew.funkimonkey.in](https://crew.funkimonkey.in)): passcode
  login (peppered hashes, lockout, session revocation), open gigs and apply flow
- **Consent recorded with evidence** for India's DPDP Act, before anyone gets contacted
- Ingest from Google Sheets via Apps Script, transactional email via Resend,
  213 automated tests in CI

> Both repos are private. I'm happy to walk through the architecture: [reach out](mailto:almanmohd15@gmail.com).

---

## 🛡️ Open Source: Security

### [**piranha**](https://github.com/4lmxn/piranha) · `Python`

> *Reproducible prompt-injection / jailbreak evaluation harness for open LLMs*

Runs published attack sets (AgentDojo, BIPIA, jailbreaks) against open models
and scores attack success rate per model, with and without each defense,
including false-positive rate and the residual gap under adaptive attacks.
Leaderboard dashboard included.

### [**Guardrail**](https://github.com/4lmxn/Guardrail) · `Python`

> *Deployable prompt-injection guardrail microservice*

FastAPI service that detects and blocks injection attempts in real time. A
regex pre-filter sits in front of a fine-tuned DeBERTa-v3 classifier, the API
is hardened with auth, rate limiting and body guards, and it ships as a pip
package that plugs into piranha as a measurable defense.

### [**security-fundamentals-portfolio**](https://github.com/4lmxn/security-fundamentals-portfolio) · `Python`

> *authlog-triage: SSH log analysis that produces audit evidence*

Parses Linux `auth.log` for brute-force and failed-login patterns and maps each
finding to the **ISO/IEC 27001 and NCA ECC 2:2024** control it evidences. Pure
standard library, read-only on input.

---

## 🚀 Also Shipped

| Product | What it is | Stack | Status |
|---|---|---|---|
| **[AllYouWant](https://allyouwant-manipal.web.app)** | Grocery delivery for Manipal: OTP auth, geo-gated serviceability, POS-synced catalog | Firebase · Firestore · JS | 🟢 **Live** |
| **[onlytribe.in](https://onlytribe.in)** | Gen-Z ethnic wear label: block-print kurtis, Meta-ads driven | Shopify (Liquid) · Meta Ads | 🟢 **Live** |
| **DailiCart** | Milk & curd subscription delivery for apartment complexes: wallet, delivery scheduling | Flutter · Firebase · Cloud Functions | 🟡 Pre-launch |

---

## 🛠️ Stack

**Secure**

![ESP32](https://img.shields.io/badge/ESP32-1a1a2e?style=for-the-badge&logo=espressif&logoColor=00FF9C)
![Arduino](https://img.shields.io/badge/Arduino-1a1a2e?style=for-the-badge&logo=arduino&logoColor=00FF9C)
![Wireshark](https://img.shields.io/badge/Wireshark-1a1a2e?style=for-the-badge&logo=wireshark&logoColor=00FF9C)
![Kali](https://img.shields.io/badge/Kali_Linux-1a1a2e?style=for-the-badge&logo=kalilinux&logoColor=00FF9C)
![Burp Suite](https://img.shields.io/badge/Burp_Suite-1a1a2e?style=for-the-badge&logo=burpsuite&logoColor=00FF9C)
![Linux](https://img.shields.io/badge/Linux-1a1a2e?style=for-the-badge&logo=linux&logoColor=00FF9C)

**Build**

![Python](https://img.shields.io/badge/Python-1a1a2e?style=for-the-badge&logo=python&logoColor=00FF9C)
![FastAPI](https://img.shields.io/badge/FastAPI-1a1a2e?style=for-the-badge&logo=fastapi&logoColor=00FF9C)
![TypeScript](https://img.shields.io/badge/TypeScript-1a1a2e?style=for-the-badge&logo=typescript&logoColor=00FF9C)
![Next.js](https://img.shields.io/badge/Next.js-1a1a2e?style=for-the-badge&logo=nextdotjs&logoColor=00FF9C)
![React](https://img.shields.io/badge/React-1a1a2e?style=for-the-badge&logo=react&logoColor=00FF9C)
![Flutter](https://img.shields.io/badge/Flutter-1a1a2e?style=for-the-badge&logo=flutter&logoColor=00FF9C)

**Run**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1a1a2e?style=for-the-badge&logo=postgresql&logoColor=00FF9C)
![Supabase](https://img.shields.io/badge/Supabase-1a1a2e?style=for-the-badge&logo=supabase&logoColor=00FF9C)
![Firebase](https://img.shields.io/badge/Firebase-1a1a2e?style=for-the-badge&logo=firebase&logoColor=00FF9C)
![PyTorch](https://img.shields.io/badge/PyTorch-1a1a2e?style=for-the-badge&logo=pytorch&logoColor=00FF9C)
![HuggingFace](https://img.shields.io/badge/Transformers-1a1a2e?style=for-the-badge&logo=huggingface&logoColor=00FF9C)

---

## 🧠 Domains

```
┌────────────────────────────────────────────────────┐
│  🏭 OT / ICS Security  SIS / ESD · IEC 61511/62443  │
│                        TRITON-class threat models   │
│                        Fail-safe & watchdog design  │
├────────────────────────────────────────────────────┤
│  🔐 Cryptography       ML-KEM · ML-DSA · AES-GCM    │
│                        PQC on embedded devices      │
├────────────────────────────────────────────────────┤
│  🤖 LLM Security       Prompt-injection defense     │
│                        Jailbreak eval harnesses     │
├────────────────────────────────────────────────────┤
│  📋 GRC                ISO 27001 · NCA ECC · NIST   │
│                        Control-mapped evidence      │
├────────────────────────────────────────────────────┤
│  🏗️  Product            Payments · delivery · ops    │
│                        Shipped to real users        │
└────────────────────────────────────────────────────┘
```

---

## 📊 Stats

<div align="center">

![Alman's GitHub Stats](https://github-readme-stats.vercel.app/api?username=4lmxn&show_icons=true&theme=chartreuse-dark&hide_border=true&bg_color=0d0d0d&title_color=00FF9C&icon_color=00FF9C)

![Streak](https://streak-stats.demolab.com?user=4lmxn&theme=chartreuse-dark&hide_border=true&background=0d0d0d&ring=00FF9C&fire=00FF9C&currStreakLabel=00FF9C)

<sub>Most product work lives in private repos, so the public numbers aren't the whole picture.</sub>

</div>

---

## 🌐 Connect

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mohammedalmann/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:almanmohd15@gmail.com)
[![Instagram](https://img.shields.io/badge/@almaaaann__-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/almaaaann_)

</div>

---

<div align="center">

*"Think in systems. Build for scale. Move with purpose."*

![Profile Views](https://komarev.com/ghpvc/?username=4lmxn&color=00FF9C&style=flat-square&label=PROFILE+VIEWS)

</div>
