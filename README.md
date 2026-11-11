<div align="center">

```
 █████╗ ██╗     ███╗   ███╗ █████╗ ███╗   ██╗
██╔══██╗██║     ████╗ ████║██╔══██╗████╗  ██║
███████║██║     ██╔████╔██║███████║██╔██╗ ██║
██╔══██║██║     ██║╚██╔╝██║██╔══██║██║╚██╗██║
██║  ██║███████╗██║ ╚═╝ ██║██║  ██║██║ ╚████║
╚═╝  ╚═╝╚══════╝╚═╝     ╚═╝╚═╝  ╚═╝╚═╝  ╚═══╝
```

### OT/ICS Security · Post-Quantum Cryptography · LLM Security · Founder

**Jubail, Saudi Arabia** · CS @ KSIT (VTU), graduating Sep 2027 · Designated Partner, DVLN Solutions LLP

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&size=15&pause=1000&color=00FF9C&center=true&vCenter=true&width=560&lines=Securing+industrial+safety+systems;ML-KEM-768+%C2%B7+ML-DSA-65+%C2%B7+AES-256-GCM;Breaking+and+defending+LLMs;Open+to+cybersecurity+roles+in+Saudi+Arabia)](https://git.io/typing-svg)

</div>

---

## ⚡ Who I Am

I build security systems that run on real hardware and products that take real
money. My focus is **the systems where a breach doesn't leak data, it moves a
valve**: industrial control and safety systems, protected with post-quantum
cryptography.

- **OT / ICS security**: safety instrumented systems, TRITON-class threats,
  fail-safe design, IEC 62443 / IEC 61511 concepts
- **Applied post-quantum crypto**: ML-KEM and ML-DSA (NIST FIPS 203/204) on
  embedded devices
- **LLM security**: prompt-injection evaluation and the guardrails that stop it
- **GRC**: ISO/IEC 27001, NCA ECC, NIST CSF, mapping evidence to controls

📍 Based in Jubail. **Open to cybersecurity internships and graduate roles in
Saudi Arabia** (OT security, GRC, security engineering).

---

## 🏭 Featured — SIS-01: a post-quantum safety instrumented system

### [**quantum-resistant-encryption**](https://github.com/4lmxn/quantum-resistant-encryption) · `Python` · `ESP32` · `Arduino`

> *A working emergency-shutdown system for industrial plant, protected end to
> end with post-quantum cryptography, and attackable live from the dashboard.*

Modeled on the **2017 TRITON/TRISIS** attack on a Saudi petrochemical plant's
safety controllers. The design question isn't *"can an eavesdropper read this"*
but *"what happens when someone is already inside."*

```
 sensor ──┐                               ┌── valve XV-101
 (ESP32)  │  ML-KEM-768 + ML-DSA-65 +     │  (dead-man watchdog:
          ▼  AES-256-GCM on every link    ▲   6 s silence ⇒ close)
      ┌──────────────────────────────────────┐
      │  logic solver: latching trip,        │◀── operator console (ML-DSA signed)
      │  signed heartbeat every 2 s,         │
      │  bounded setpoint policy             │──▶ dashboard (PIN-gated, holds no key)
      └──────────────────────────────────────┘
                       ▲
                  attacker (10 live scenarios)
```

- **Trips latch.** Only a signed operator reset clears them. A plant cooling
  down is not proof the fault is gone.
- **Losing the network closes the valve.** Cutting the cable *performs* the
  shutdown, the exact reversal of what TRITON tried.
- **A valid signature isn't enough.** A correctly signed request for an
  11,100 °C setpoint is refused exactly like an unsigned one, because
  authentication and safety validity are two separate gates.
- 69 automated tests · threat model · IEC 62443 / 61511 mapping · research
  paper in progress · team project, I'm the lead engineer.

---

## 🛡️ Open Source — Security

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

```
        ┌──────────────┐        ┌───────────────────────────┐
input ─▶│  Heuristic   │───────▶│   DeBERTa-v3 classifier   │──▶ allow / block
        │ regex filter │  pass  │      (ensemble vote)      │
        └──────────────┘        └───────────────────────────┘
                  ▲                          │
                  └──── piranha eval harness ┘
```

### [**security-fundamentals-portfolio**](https://github.com/4lmxn/security-fundamentals-portfolio) · `Python`

> *authlog-triage: SSH log analysis that produces audit evidence*

Parses Linux `auth.log` for brute-force and failed-login patterns and maps each
finding to the **ISO/IEC 27001 and NCA ECC 2:2024** control it evidences. Pure
standard library, read-only on input.

---

## 🚀 Shipping

| Product | What it is | Stack | Status |
|---|---|---|---|
| **[AllYouWant](https://allyouwant-manipal.web.app)** | Grocery delivery for Manipal: OTP auth, geo-gated serviceability, POS-synced catalog | Firebase · Firestore · JS | 🟢 **Live** |
| **[onlytribe.in](https://onlytribe.in)** | Gen-Z ethnic wear label: block-print kurtis, Meta-ads driven | Shopify (Liquid) · Meta Ads | 🟢 **Live** |
| **DailiCart** | Milk & curd subscription delivery for apartment complexes: wallet, delivery scheduling | Flutter · Firebase · Cloud Functions | 🟡 Pre-launch |
| **Funki Monkey** | Event-staffing workforce infra: WhatsApp channel, labour compliance enforced in the database, non-custodial payouts | Next.js · Supabase Postgres · WhatsApp Cloud API | 🟡 Building |

> Product repos are private. Happy to walk through the architecture: [reach out](mailto:almanmohd15@gmail.com).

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
│  🏭 OT / ICS Security  Safety instrumented systems  │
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
