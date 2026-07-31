<div align="center">

```
 █████╗ ██╗     ███╗   ███╗ █████╗ ███╗   ██╗
██╔══██╗██║     ████╗ ████║██╔══██╗████╗  ██║
███████║██║     ██╔████╔██║███████║██╔██╗ ██║
██╔══██║██║     ██║╚██╔╝██║██╔══██║██║╚██╗██║
██║  ██║███████╗██║ ╚═╝ ██║██║  ██║██║ ╚████║
╚═╝  ╚═╝╚══════╝╚═╝     ╚═╝╚═╝  ╚═╝╚═╝  ╚═══╝
```

### Founder · Systems Builder · LLM Security Researcher

**Bangalore, India** · CS @ KSIT (VTU) · Designated Partner, DVLN Solutions LLP

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&size=15&pause=1000&color=00FF9C&center=true&vCenter=true&width=520&lines=Shipping+consumer+apps+for+India;Breaking+and+defending+LLMs;Flutter+%C2%B7+Firebase+%C2%B7+Next.js+%C2%B7+FastAPI;Think+in+systems.+Build+for+scale.)](https://git.io/typing-svg)

</div>

---

## ⚡ Who I Am

I build **real products that take real money**, not demos. Four shipped apps, a
registered LLP, and a security research track running alongside.

Two things I care about most:

- **Consumer infrastructure for India** — payments, delivery, subscriptions,
  marketplaces. Systems that survive contact with actual users and actual UPI.
- **LLM security** — prompt injection, jailbreak evaluation, and the guardrails
  that stop them. Adversarial by instinct, reproducible by discipline.

---

## 🚀 Shipping

| Product | What it is | Stack | Status |
|---|---|---|---|
| **[AllYouWant](https://allyouwant-manipal.web.app)** | Grocery delivery for Manipal — OTP auth, geo-gated serviceability, POS-synced catalog | Firebase · Firestore · JS | 🟢 **Live** |
| **[onlytribe.in](https://onlytribe.in)** | Gen-Z ethnic wear label — block-print kurtis, Meta-ads driven | Shopify (Liquid) · Meta Ads | 🟢 **Live** |
| **DailiCart** | Milk & curd subscription delivery for apartment complexes — wallet, escrow, delivery scheduling | Flutter · Firebase · Cloud Functions | 🟡 Pre-launch |
| **ThePetStore** | Pet-care operating system — products as the front door, recurring services as the business | Next.js · TypeScript · Firebase · Razorpay | 🟡 Building |
| **Funki Monkey V2** | Discord-first creator & gig marketplace for India — escrow, two-key fair-pay release, skill guilds, 8% fees vs Fiverr's 20% | FastAPI · discord.py · Firestore | 🟡 Building |

> Product repos are private. Happy to walk through architecture — [reach out](mailto:almanmohd15@gmail.com).

---

## 🛡️ Open Source — LLM Security

### [**piranha**](https://github.com/4lmxn/piranha) · `Python`

> *Reproducible prompt-injection / jailbreak evaluation harness for open LLMs*

Attack corpus, defense layers, and adaptive-attack analysis wired into one
repeatable pipeline — plus a leaderboard dashboard so results are comparable
across models instead of anecdotal.

### [**Guardrail**](https://github.com/4lmxn/Guardrail) · `Python`

> *Deployable prompt-injection guardrail microservice*

FastAPI service that detects and blocks injection attempts in real time.
Ensemble detector — regex pre-filter in front of a fine-tuned DeBERTa-v3
classifier — shipped as a standalone pip package so it drops into any agent as a
defense plugin. React playground included.

```
        ┌──────────────┐        ┌───────────────────────────┐
input ─▶│  Heuristic   │───────▶│   DeBERTa-v3 classifier   │──▶ allow / block
        │ regex filter │  pass  │      (ensemble vote)      │
        └──────────────┘        └───────────────────────────┘
                  ▲                          │
                  └──── piranha eval harness ┘
```

---

## 🛠️ Stack

**Build**

![Flutter](https://img.shields.io/badge/Flutter-1a1a2e?style=for-the-badge&logo=flutter&logoColor=00FF9C)
![Dart](https://img.shields.io/badge/Dart-1a1a2e?style=for-the-badge&logo=dart&logoColor=00FF9C)
![Next.js](https://img.shields.io/badge/Next.js-1a1a2e?style=for-the-badge&logo=nextdotjs&logoColor=00FF9C)
![TypeScript](https://img.shields.io/badge/TypeScript-1a1a2e?style=for-the-badge&logo=typescript&logoColor=00FF9C)
![Python](https://img.shields.io/badge/Python-1a1a2e?style=for-the-badge&logo=python&logoColor=00FF9C)
![FastAPI](https://img.shields.io/badge/FastAPI-1a1a2e?style=for-the-badge&logo=fastapi&logoColor=00FF9C)
![React](https://img.shields.io/badge/React-1a1a2e?style=for-the-badge&logo=react&logoColor=00FF9C)

**Run**

![Firebase](https://img.shields.io/badge/Firebase-1a1a2e?style=for-the-badge&logo=firebase&logoColor=00FF9C)
![Firestore](https://img.shields.io/badge/Firestore-1a1a2e?style=for-the-badge&logo=googlecloud&logoColor=00FF9C)
![Razorpay](https://img.shields.io/badge/Razorpay-1a1a2e?style=for-the-badge&logo=razorpay&logoColor=00FF9C)
![Vercel](https://img.shields.io/badge/Vercel-1a1a2e?style=for-the-badge&logo=vercel&logoColor=00FF9C)
![Linux](https://img.shields.io/badge/Linux-1a1a2e?style=for-the-badge&logo=linux&logoColor=00FF9C)

**Break**

![Kali](https://img.shields.io/badge/Kali_Linux-1a1a2e?style=for-the-badge&logo=kalilinux&logoColor=00FF9C)
![Burp Suite](https://img.shields.io/badge/Burp_Suite-1a1a2e?style=for-the-badge&logo=burpsuite&logoColor=00FF9C)
![PyTorch](https://img.shields.io/badge/PyTorch-1a1a2e?style=for-the-badge&logo=pytorch&logoColor=00FF9C)
![HuggingFace](https://img.shields.io/badge/Transformers-1a1a2e?style=for-the-badge&logo=huggingface&logoColor=00FF9C)

---

## 🧠 Domains

```
┌────────────────────────────────────────────────────┐
│  🔐 LLM Security      Prompt-injection defense      │
│                       Jailbreak eval harnesses      │
│                       Adversarial red-teaming       │
├────────────────────────────────────────────────────┤
│  🏗️  Product           Consumer apps for India       │
│                       Payments · escrow · delivery  │
│                       Marketplace & guild systems   │
├────────────────────────────────────────────────────┤
│  📣 Growth            Meta ads strategy             │
│                       Gen-Z brand building          │
│                       Funnel attribution            │
├────────────────────────────────────────────────────┤
│  💹 Investing         Indian equity markets         │
│                       ELSS · Gold ETFs              │
│                       Halal-compliant portfolios    │
└────────────────────────────────────────────────────┘
```

---

## 📊 Stats

<div align="center">

![Alman's GitHub Stats](https://github-readme-stats.vercel.app/api?username=4lmxn&show_icons=true&theme=chartreuse-dark&hide_border=true&bg_color=0d0d0d&title_color=00FF9C&icon_color=00FF9C)

![Streak](https://streak-stats.demolab.com?user=4lmxn&theme=chartreuse-dark&hide_border=true&background=0d0d0d&ring=00FF9C&fire=00FF9C&currStreakLabel=00FF9C)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=4lmxn&layout=compact&theme=chartreuse-dark&hide_border=true&bg_color=0d0d0d&title_color=00FF9C)

<sub>Most product work lives in private repos — public language split isn't the whole picture.</sub>

</div>

---

## 🌐 Connect

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mohammedalmann/)
[![Instagram](https://img.shields.io/badge/@almaaaann__-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/almaaaann_)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:almanmohd15@gmail.com)

</div>

---

<div align="center">

*"Think in systems. Build for scale. Move with purpose."*

![Profile Views](https://komarev.com/ghpvc/?username=4lmxn&color=00FF9C&style=flat-square&label=PROFILE+VIEWS)

</div>
