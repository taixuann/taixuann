## Hi, I'm Tai

[![Portfolio](https://img.shields.io/badge/Portfolio-222222?style=flat-square)](https://taixuann.github.io/academic-portfolio/)

Materials scientist from Hanoi. I graduated from the **University of Science and Technology of Hanoi (USTH)** in Advanced Materials Science and Nanotechnology.

📌 **Currently applying to PhD programs.**

I'm not a trained programmer. I build small tools for my own research with AI as my copilot, and I stay the pilot.

### Research

I'm interested in charge transport at interfaces: how conductive states form, relax, and can be controlled. So far I've worked on plasmonic FDTD simulation, a home-built 80 K cryostat, and resistive switching in polydopamine films. Details are on my [portfolio](https://taixuann.github.io/academic-portfolio/).

### Why I build

Research has two kinds of work: the thinking (what to ask, how to design the experiment, what the result means) and the routine (parsing instrument files, plotting, formatting, drafting). I build small tools so AI can take more of the routine, and I can spend more of my time on the thinking. I make the decisions; the tools just clear the way.

```mermaid
flowchart LR
    Q["Research question"] --> T["Think: design the experiment"]
    T --> R["Routine: parse, plot, format, draft"]
    R --> I["Interpret the result"]
    I --> Q
    AI(["AI copilot"]) -.-> R
    classDef human fill:#f2f2f2,stroke:#333,color:#111;
    classDef ai fill:#333,stroke:#333,color:#fff;
    class Q,T,I human;
    class R human;
    class AI ai;
```

**Where this shows up**
- **RawView** reads lab instrument files, so plotting isn't a manual step.
- **rstack** keeps a research project moving from idea to write-up.

Others are doing the same: in a Nature Chemical Engineering study of a self-driving lab, an "AI advisor" kept humans in charge of the decisions while AI handled the data, and the polymer they made performed 150% better than one from the previous best method ([UChicago](https://news.uchicago.edu/story/ai-advisor-helps-scientists-steer-autonomous-labs)).

### Publications

- **Nguyen, T. X.**, Le, T., Tran, V. T., Nguyen, Q. *Electric Field-Driven Interfacial Proton-Coupled Electron Transfer in Protonated Polydopamine Junctions.* Submitted to *Nano Letters*.

### What I'm building

- [**RawView**](https://github.com/taixuann/raw-viewer): an offline, read-only viewer and CLI for lab instrument raw data, with publication-style plots.
- [**rstack**](https://github.com/taixuann/rstack): a Claude Code / Codex plugin that guides a research project from first idea to publication.
- [**typst-usth-template**](https://github.com/taixuann/typst-usth-template): a Typst thesis template for USTH students.
- [**academic-portfolio**](https://github.com/taixuann/academic-portfolio): my personal academic website.

### My copilots

![Claude Code](https://img.shields.io/badge/Claude_Code-222222?style=flat-square&logo=claude&logoColor=white)
![Antigravity](https://img.shields.io/badge/Antigravity-222222?style=flat-square)

If anything here helps your work, feel free to use it.
