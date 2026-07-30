# Hi, I'm Rodrigo Mattos 👋

I'm a coach driver based in Queenstown, New Zealand, transforming real passenger and transport challenges into practical software.

My experience working directly with international travellers has given me a close view of the uncertainty passengers can face while finding a coach, boarding, following a journey or understanding what happens at each stop.

I am now using those observations to build two connected projects under the LUMI name.

## 🌿 A small idea with a long road ahead

**i te huarahi katoa · all the way** is the working slogan behind LUMI — and perhaps, one day, the slogan of a real company.

That may be a slightly ambitious idea for a coach driver building software between work shifts. The chances of everything going exactly as imagined are probably not spectacular, but every route has to begin with a first stop. 🙂

The idea behind the slogan is simple: LUMI should support people throughout the journey — reducing uncertainty, explaining the next relevant step and helping passengers feel that they are not travelling alone.

For now, LUMI is a growing family of experimental projects built from real transport experience, curiosity and a lot of learning along the way.

The Māori wording is currently a working slogan and would be reviewed with a fluent Māori speaker or appropriate cultural adviser before any formal or commercial use.

## 🚌 LUMI Bus Guidance

### Passenger Journey Guidance for Coach Travel

LUMI Bus Guidance is a progressive web application designed to accompany passengers through a coach journey.

The project is shaped by situations I have observed while working with travellers in New Zealand.

It is being developed to help passengers:

- identify the correct coach;
- understand the boarding process;
- show their booking name to the driver;
- follow the correct sequence of stops;
- receive guidance near pickup, rest and drop-off locations;
- understand when to remain onboard or return to the coach;
- access essential journey information offline;
- feel supported while travelling in an unfamiliar country.

The current prototype explores:

- deterministic journey-state logic;
- GPS and route progression;
- boarding confirmation;
- stop approach and arrival guidance;
- rest-stop instructions;
- foreground and background notifications;
- offline-first passenger information;
- multilingual guidance;
- responsive interfaces for phones and foldable devices;
- progressive web application installation;
- browser simulation and automated testing.

### Current engineering milestone

The first controlled MVP workflow is now being validated on the **IC9556 Queenstown → Christchurch corridor**.

Recent development work includes:

- hardening Service Worker installation and offline updates;
- protecting the previous working offline version when an update fails;
- aligning the passenger journey, route progression and simulator around the same operational stop sequence;
- correcting the passenger progression from Omarama directly to Twizel;
- separating operational passenger stops from conditional timetable locations;
- redesigning the internal Dev Suite so the passenger application remains the single source of truth;
- adding a guided, step-by-step IC9556 testing workflow;
- adding live readiness checks before artificial route simulation can begin;
- locking unsafe simulation controls while a route test is running;
- simulating GPS and internet availability without overwriting the passenger journey;
- adding automated regression tests for offline caching, route alignment, stop alerts, journey UI and responsive layouts.

The current focus is controlled corridor testing, offline reliability, real-device validation and improving the clarity of the passenger experience.

LUMI Bus Guidance remains an active prototype under development. It is not affiliated with or endorsed by InterCity or any transport operator.

## 👁️ LUMI OCO

### Computer Vision for Passenger Counting and Boarding Flow Analysis

LUMI OCO is an experimental computer-vision project focused on passenger counting and movement around coach boarding areas.

The project explores:

- detecting and counting passengers;
- analysing passengers entering and leaving a coach;
- monitoring movement around doors and interior areas;
- selecting configurable detection regions;
- reducing duplicate passenger counts;
- processing recorded video or live camera footage;
- reviewing passenger flow during boarding and disembarking;
- presenting operational information through a simple visual interface.

LUMI OCO is currently a research prototype.

It is not a certified safety system and does not replace driver responsibility, passenger manifests or approved vehicle and company procedures.

## 🚌 Why I started building LUMI

Working directly with passengers showed me that many travel problems are not caused by missing information.

They are often caused by uncertainty at the exact moment someone needs help:

- Is this my coach?
- Am I waiting in the correct place?
- What should I show the driver?
- Can I leave the coach here?
- How long do I have at this stop?
- When should I return?
- Is this where I need to get off?

I began building LUMI to transform those daily observations into practical, calm and human-centred tools.

## 🧰 What I'm currently learning and applying

- JavaScript;
- progressive web applications;
- deterministic journey-state systems;
- GPS, geofencing and route progression;
- offline-first application design;
- service workers and mobile notifications;
- responsive interfaces;
- computer vision and video analysis;
- passenger detection and counting;
- browser-based simulation;
- Playwright testing and QA;
- Git and GitHub workflows;
- applied AI for mobility and transport.

## 🎯 Current goal

My goal is to transition from professional driving into applied AI and software development while continuing to use my transport experience as a product and domain advantage.

I am focused on building useful systems, documenting what I learn and developing LUMI Bus Guidance and LUMI OCO into strong real-world portfolio projects.

## 📍 Based in

Queenstown, New Zealand 🇳🇿

---

> **i te huarahi katoa · all the way**  
> Building practical technology from real transport experience — and seeing where the road leads.
