---
layout: page
title: About the developer
permalink: /developer/
description: "The person behind Asgard — a plant-floor engineer who learned to code to fix his own tools."
---

I'm Adam Bick. I've spent more than twenty years in manufacturing plants: first as an apprentice maintenance technician, then as a coatings engineer, an environmental engineer, and now a reliability engineer. Asgard is the software I kept wishing someone would build for that work. Eventually I stopped waiting and built it myself.

## Background

I started with a wrench, not a keyboard. A maintenance apprenticeship taught me how equipment actually fails, and a controls background taught me how it's supposed to run. From there I moved into industrial coatings: launching e-coat lines for GM programs at Metalsa, then leading process improvements across three facilities at Nailor Industries. At Gestamp I ran environmental compliance alongside paint operations, and that's where the paperwork side of EHS became my daily reality.

Today I'm a Reliability and Continuous Improvement Engineer at Schneider Electric in Lexington, Kentucky, focused on paint line and wastewater treatment operations.

That path shapes the software. Every tool in Asgard is built by someone who has filled out the manifest, sat through the audit, and chased the corrective action to closure.

### Why Asgard exists

Years of running compliance programs, coordinating ISO 14001 and 45001 audits, writing hazardous waste manifests, and tracking corrective actions across facilities left me with one conclusion: EHS professionals are stuck choosing between expensive SaaS platforms that lock in their data and spreadsheets held together with good intentions.

Asgard is a third option. The tools run locally, ship as a single binary, and keep your data on your own machine. They work on their own or together, and they're open source under GPL-3.0, so nobody, me included, can take them away from you.

### Credentials

- **Certified EHS Manager** (ISO 45001 / ISO 14001) and **ISO Lead Auditor**
- OSHA 30-Hour certified; Michigan EGLE Storm Water Operator
- Built an integrated ISO 14001/45001 management system, merging two legacy systems into one framework
- Cut recordable safety incidents by 50% through systematic hazard identification
- Defended a RCRA waste characterization when an external ISO auditor challenged it
- Published in *Products Finishing* on industrial pretreatment processes

### How I build

Go is my primary language, with Python, TypeScript, Rust, and Julia when the job calls for them. Asgard's tools are written in Go and Rust because a single binary with nothing else to install is the right shape for software whose users are compliance professionals, not developers. Data lives in plain files or SQLite for the same reason: nothing else to install, no server to run.

Alongside the software I maintain the [EHS Ontology](/ehs-ontology/), a formal model of the EHS compliance domain, and I've written a paper framing compliance as a formal optimization problem. The goal is tools that understand how regulations, permits, and obligations connect to each other, not just forms that store them.

### On AI

I treat AI as a partnership. It handles the work it does faster than people, and people keep the judgment, the context, and the accountability. Asgard follows the same rule: AI assistance where it earns its place, human judgment where the stakes demand it.

The right way to use AI isn't to hand over the wheel. It's to have a capable co-pilot.

### Get in touch

- GitHub: [asgardehs](https://github.com/asgardehs)
- Email: [asgardehs@proton.me](mailto:asgardehs@proton.me)

The full disclosure process and expected response times are documented in
the [security policy](/security/).
