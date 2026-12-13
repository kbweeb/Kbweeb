# Hi, I'm Kwabena (KB) 👋

**Computer Engineering student at KNUST, Ghana**, focused on **embedded systems**: firmware, real-time systems, and the hardware and software that sit close to the metal.

I like building things all the way down, from a Cortex-M scheduler written in C and assembly, to the backend and dashboard that turn sensor data into something people can use.

---

## 🔧 What I work on

- **Embedded & real-time systems:** bare-metal C on ARM Cortex-M, ESP32 firmware, interrupts, scheduling, memory protection
- **Digital design & DSP:** VHDL, FIR filters, signal processing pipelines
- **IoT & connected devices:** sensor data over Zigbee/MQTT, WebSockets and REST into live dashboards
- **Distributed & backend systems:** Raft consensus in Rust, Spring Boot, ASP.NET Core, FastAPI

## 💼 Experience

- **Robotics Trainer**, Mikrobot Academy, Kumasi: teaching robotics and electronics, and building the GPS Fleet Tracker
- **Intern**, NCR Technology Solutions, Accra: built AI Desk, an internal helpdesk and knowledge-retrieval platform
- **Software / Systems Intern**, Apex Bank Ghana: C#, ASP.NET Core and enterprise backend systems (MICR cheque processing)
- **IoT Testing Engineer Intern**, IoT Network Hub Ghana: testing and validating IoT devices and networked systems

---

## 🚀 Featured projects

### 🚗 AI-Powered On-Board Vehicle Health Analyzer *(final-year project, in progress)*
An ESP32 with an ELM327 adapter reads live OBD-II fault data from a car. A Spring Boot backend stores it in PostgreSQL, and a FastAPI service uses retrieval-augmented AI (Qdrant) to explain faults and suggest fixes on a C# dashboard.
`ESP32` `C/C++` `Spring Boot` `FastAPI` `Qdrant` `ASP.NET Core`

### 🧠 [Cortex-M3 Microkernel + Raft Cluster](https://github.com/kbweeb/Raft-Cluster-Research)
A small preemptive microkernel for the ARM Cortex-M3: PendSV context switching, SVC system calls, priority scheduling, MPU task isolation and IPC, running in QEMU. In the same repo, a Raft consensus cluster in Rust with a write-ahead log, PostgreSQL persistence and a live Next.js visualizer.
`C` `ARM assembly` `QEMU` `Rust` `Next.js`

### 🔐 [Smart Door Access Control System](https://github.com/kbweeb/SDALS-)
A Zigbee smart lock managed locally through a USB coordinator, Zigbee2MQTT and Mosquitto, with a Spring Boot API, PostgreSQL and an ASP.NET Core admin dashboard. *(Team project)*
`Zigbee` `MQTT` `Spring Boot` `PostgreSQL` `ASP.NET Core`

### 📍 [GPS Fleet Tracker](https://github.com/kbweeb/embedded-systems-project) · [live demo](https://embedded-systems-project.vercel.app)
Real-time tracking of multiple devices on a live map, plus the embedded pieces behind it: an 8-tap FIR filter in VHDL, a ring buffer in C, and Python DSP for filtering and FFT analysis.
`VHDL` `C` `Python` `Node.js` `WebSockets` `React`

### 🏋️ [SpotMe](https://github.com/kbweeb/SpotMe)
A local AI workout assistant: webcam pose estimation for rep counting and exercise classification.
`Python` `FastAPI` `MediaPipe` `React`

### 🤖 [NCR AI Desk](https://github.com/kbweeb/NCR-AI-Desk)
An internal workplace assistant with directory and policy answers, document handling and a RAG copilot.
`Java` `Spring Boot` `Qdrant` `RAG`

<details>
<summary><b>More projects</b></summary>

- [MICR Cheque Processing System](https://github.com/kbweeb/Micr): a layered .NET 8 banking app for MICR cheque processing
- [Encrypted Bank System](https://github.com/kbweeb/Encrypted-Bank-System): a C++ bank manager with encrypted account storage ([live](https://encrypted-bank-system.vercel.app))
- [Cellular Automata](https://github.com/kbweeb/Cellular-Automata): a configurable Game of Life simulator in Python ([live](https://cellular-automata-cyan.vercel.app))
- [Golden Eagle Booking](https://github.com/kbweeb/Golden-Eagle-booking): cinema seat reservation in Next.js
- [2D Platformer](https://github.com/kbweeb/2D-game-platformer): Unity AI enemies with behaviour trees, plus procedural levels
- [Anime Chatbot API](https://github.com/kbweeb/anime-chatbot-api): an LLM chat API in C# and serverless JS ([live](https://anime-chatbot-api.vercel.app))
- [Space Shooter](https://github.com/kbweeb/Space-Shooter): a WinForms arcade game in C#

</details>

---

## 🛠️ Tools

**Languages:** C · C++ · ARM assembly · VHDL · Python · Rust · Java · C# · TypeScript
**Hardware:** ESP32 · Arduino · ARM Cortex-M · Zigbee · sensors and servos
**Frameworks:** Spring Boot · ASP.NET Core · FastAPI · React / Next.js
**Tooling:** GCC (arm-none-eabi) · QEMU · KiCad · Tinkercad · Docker · Git · PostgreSQL

---

## 📫 Get in touch

- 🌐 Portfolio: [kwabena-boateng.vercel.app](https://kwabena-boateng.vercel.app)
- 📧 Email: kbweeb.01@gmail.com
