# Hi, I'm Rodrigo Mattos 👋

I'm a coach driver based in Queenstown, New Zealand, turning real transport and passenger problems into practical software projects.

Working directly with international travellers has given me a close view of the uncertainty passengers often face during coach travel: finding the correct coach, boarding with confidence, understanding stops, knowing when to return, and following a journey in an unfamiliar country.

I am now using those real-world observations to build practical software, learn modern development workflows, and transition from professional driving into applied AI and software development.

---

## 🌿 LUMI — i te huarahi katoa · all the way

**LUMI** is a growing family of experimental transport technology projects shaped by real coach operations in New Zealand.

The working slogan behind LUMI is:

> **i te huarahi katoa · all the way**

The idea is simple: LUMI should support people throughout the journey — reducing uncertainty, explaining the next relevant step, and helping passengers feel that they are not travelling alone.

It may be an ambitious idea for a coach driver building software between work shifts, but every route has to begin with a first stop. 🙂

The Māori wording is currently a working slogan and would be reviewed with a fluent Māori speaker or appropriate cultural adviser before any formal or commercial use.

---

## 🚌 LUMI Bus Guidance

### Passenger Journey Guidance for Coach Travel

**LUMI Bus Guidance** is a progressive web application designed to accompany passengers through a coach journey.

The project is shaped by situations I have personally observed while working with travellers in New Zealand.

It is being developed to help passengers:

* identify the correct coach;
* understand the boarding process;
* show their booking name to the driver;
* follow the correct sequence of stops;
* receive guidance near pickup, rest and drop-off locations;
* understand when to remain onboard or return to the coach;
* access essential journey information offline;
* feel supported while travelling in an unfamiliar country.

The current prototype explores:

* deterministic journey-state logic;
* GPS and route progression;
* boarding confirmation;
* stop approach and arrival guidance;
* rest-stop instructions;
* foreground and background notifications;
* offline-first passenger information;
* multilingual guidance;
* responsive interfaces for phones and foldable devices;
* progressive web application installation;
* browser simulation and automated testing.

### Current engineering milestone

The first controlled MVP workflow is being validated on the **IC9556 Queenstown → Christchurch** corridor.

Recent development work includes:

* hardening Service Worker installation and offline updates;
* protecting the previous working offline version when an update fails;
* aligning the passenger journey, route progression and simulator around the same operational stop sequence;
* correcting the passenger progression from Omarama directly to Twizel;
* separating operational passenger stops from conditional timetable locations;
* redesigning the internal Dev Suite so the passenger application remains the single source of truth;
* adding a guided, step-by-step IC9556 testing workflow;
* adding live readiness checks before artificial route simulation can begin;
* locking unsafe simulation controls while a route test is running;
* simulating GPS and internet availability without overwriting the passenger journey;
* adding automated regression tests for offline caching, route alignment, stop alerts, journey UI and responsive layouts;
* improving real-device mobile behaviour and offline reliability.

The current focus is controlled corridor testing, offline reliability, real-device validation, simulation safety and improving the clarity of the passenger experience.

**LUMI Bus Guidance remains an active prototype under development.**
It is not affiliated with or endorsed by InterCity, GreatSights, Waka Kotahi / NZTA, or any transport operator.

---

## 👁️ LUMI OCO

### Computer Vision for Passenger Counting and Boarding Flow Analysis

**LUMI OCO** is an experimental computer-vision project focused on passenger counting and movement around coach boarding areas.

The project explores:

* detecting and counting passengers;
* analysing passengers entering and leaving a coach;
* monitoring movement around doors and interior areas;
* selecting configurable detection regions;
* reducing duplicate passenger counts;
* processing recorded video or live camera footage;
* reviewing passenger flow during boarding and disembarking;
* presenting operational information through a simple visual interface.

LUMI OCO is currently a research prototype.

It is not a certified safety system and does not replace driver responsibility, passenger manifests, approved company procedures, or official vehicle safety systems.

---

## 🚦 ClearLane NZ

### Independent New Zealand Road Code Study App

**ClearLane NZ** is a separate learning project focused on helping people study for the New Zealand Road Code / Driver Theory Test.

The goal is to build a simple, modern and offline-first study app for new drivers, immigrants and learners preparing for the theory test in New Zealand.

ClearLane NZ is designed to be:

* original and independent;
* offline-first;
* simple to use on mobile;
* built with Vite and vanilla JavaScript modules;
* structured with local engines for practice, mock tests, mistakes, spaced review and progress;
* prepared for optional Firebase integration in the future;
* suitable as a small commercial or freemium product later.

The project currently includes:

* practice mode;
* mock test logic;
* mistake review;
* spaced learning;
* progress tracking;
* local storage migration;
* PWA support;
* Service Worker offline caching;
* mobile visual improvements;
* Firebase stubs disabled by default;
* early automated checks and build validation.

ClearLane NZ is an independent study tool and is not affiliated with or endorsed by Waka Kotahi / NZTA.

---

## 🚌 Why I started building these projects

Working directly with passengers showed me that many travel problems are not caused by missing information.

They are often caused by uncertainty at the exact moment someone needs help:

* Is this my coach?
* Am I waiting in the correct place?
* What should I show the driver?
* Can I leave the coach here?
* How long do I have at this stop?
* When should I return?
* Is this where I need to get off?

I began building LUMI to transform those daily observations into practical, calm and human-centred tools.

ClearLane NZ grew from the same idea: using software to make confusing transport-related experiences clearer, simpler and more accessible.

---

## 🧰 What I'm currently learning and applying

* JavaScript;
* Vite;
* progressive web applications;
* offline-first application design;
* Service Workers;
* local storage and app state;
* deterministic journey-state systems;
* GPS, geofencing and route progression;
* mobile-first responsive interfaces;
* browser-based simulation;
* Playwright testing and QA;
* regression testing;
* Git and GitHub workflows;
* computer vision and video analysis;
* passenger detection and counting;
* applied AI for mobility and transport;
* product thinking from real-world operational experience.

---

## 🎯 Current goal

My goal is to transition from professional driving into applied AI and software development while continuing to use my transport experience as a product and domain advantage.

I am focused on building useful systems, documenting what I learn, improving my GitHub portfolio, and developing **LUMI Bus Guidance**, **LUMI OCO** and **ClearLane NZ** into strong real-world portfolio projects.

---

## 📍 Based in

Queenstown, New Zealand 🇳🇿

---

**i te huarahi katoa · all the way**
Building practical technology from real transport experience — and seeing where the road leads.
