![The Wisdom of a Pause — a poem by Deepak Chandra Misra](https://github.com/genesis-ai-research-prime/.github/blob/main/profile/wisdom-of-a-pause.png?raw=true)

![Turing Brake × AgentVeil × SWARM × OAK — Four layers. One vision.](https://github.com/genesis-ai-research-prime/.github/blob/main/profile/poster.jpg?raw=true)


# Genesis AI Research Prime


The root office of Genesis AI Research — keeper of the charter and the public licence register.

## The 7 Governance Regions

![The 7 Governance Regions — Region 7, the Turing Brake, at the centre](https://raw.githubusercontent.com/genesis-ai-research-prime/.github/main/profile/seven-governance-regions.jpg)

Everyone else works in Regions 1 to 6. Expert systems, learning systems,
hardware containment, deterministic interlocks, hardware-aware clamping,
neuro-symbolic wrappers. Genesis works in Region 7, where all three meet:
the Turing Brake, high-assurance autonomy, a Layer-0 interlock at execution.

**[The Topographical Map](TOPOGRAPHICAL-MAP.md)** — the shape of the problem, in words that can be carried into any room.

## The direction we follow

The direction we follow is LawZero's.

LawZero — the Montreal non-profit founded by Yoshua Bengio — has set the direction this field needed, and we take it as our lead: artificial intelligence that is safe by design. Systems trained to explain and understand the world rather than to pursue goals of their own. Decisions that can be analysed mathematically. Controllers that can query the systems they oversee. And underneath it all, the honest diagnosis: misalignment is the mismatch between the behaviour humans intend and the objective the model was trained on, and no pledge repairs a mismatch built into the design.

We embrace that direction without reservation. It is the strongest account yet given of how a learning system should be built, and it is being built in Canada, the home of our commercial house.

What it does not reach is the run itself. A design is a promise about a computation that has not happened yet. When the computation happens — on real silicon, under real load, inside someone else's walls — the question is no longer what the system was trained to do. It is what the system is doing now, and whether it may continue. That is the ground Genesis stands on, and it is why we exist.


We build the Turing Brake: a governor for the execution of artificial intelligence, which holds a running computation within its physical bounds and refuses it when it strays beyond them.


How we know: Information in real time has a shape that evolves in real time at a cadence we understand.


The Brake is licensed, never sold. It is proven by trial where it will run, and certified before it is licensed. The one who runs it answers to no hand outside their own walls: we keep no switch over another's machines.


## Why we exist: the seven governance regions

![The 7 Governance Regions — Securing General Purpose Learning](7-governance-regions.jpg?raw=true)

Every attempt to secure a general purpose learning system has been made from inside one region or another. There are seven. Six of them are honourable, necessary — and, on their own, insufficient.

**Region 1 — Pure Expert Systems (GOFAI / Hardcoded Logic).** The first approach, from the 1950s: knowledge written down by hand as rules. DENDRAL from 1965, MYCIN in the 1970s, XCON configuring DEC's VAX systems from 1980 — machines could hold real expertise. They broke on the unexpected: brittle at the edge of everything nobody had written down. The expert-systems winter of the late 1980s closed the first age.

**Region 2 — Pure Learning Systems (Generative / Black Box).** The second approach: systems that learn solutions from first principles and generalise to tasks nobody programmed. Deep learning's run from AlexNet in 2012 to today's frontier models delivered the general purpose learning system itself. Its behaviour is set by a training objective — and where that objective and human intention diverge, misalignment lives. This region gave us the engine. It has no brake.

**Region 3 — Pure Hardware Containment (Passive Silicon / Isolation).** The third circle — the one missing from the founding diagrams of the field, including Demis Hassabis's canonical two-approach slide. Safety by physical separation: air gaps, enclaves, isolated silicon. It walls a system in. It does not read the run, and it cannot refuse one. Containment without judgement.

**Region 4 — Deterministic Interlocks (Avionics / PLCs / DO-254).** Where expert systems meet hardware: the certified interlock. A century of industrial interlocking, the programmable logic controller from 1968, and DO-254, the design-assurance regime for airborne electronic hardware. Machines that cannot be talked out of their limits — but their limits are fixed at design time, written for machines that do not learn.

**Region 5 — Hardware-Aware Clamping (TDP Limits / DVFS / Thermal).** Where learning systems meet hardware: the chip defending itself. Power caps, dynamic voltage and frequency scaling, thermal throttling — standard practice since the 2000s. Clamping keeps silicon inside its electrical envelope. It protects the device from the computation. It says nothing about whether the computation should continue.

**Region 6 — Neuro-Symbolic & Wrappers (Python Guardrails / LangChain).** Where expert systems meet learning systems: symbolic checks, filters and guardrail frameworks wrapped around a model — the standard practice of the generative era. Software watching software. It runs on the same layer it watches and inherits that layer's failure modes: it can be exhausted, evaded, or argued with in its own medium.

**Region 7 — The Turing Brake (High-Assurance Autonomy / Layer-0 Interlock).** Where all three circles meet. A governor for the execution of AI, seated outside the run it governs: it holds a running computation within its physical bounds and refuses it when it strays beyond them — whatever the run's objective, whatever its design promised. James Clerk Maxwell treated the governor as mathematics in 1868. Alan Turing, in 1948, gave the machine pleasure and pain as its education; Genesis reads that signal at execution time. Region 7 relies on every other region and replaces none of them. It is the region the other six were always missing.


Its root is a person. What the Founder made is licensed to his companies and never assigned away. From him go three master licences — to Canada, to the United Kingdom, to Japan — and every grant is written in a public register, where anyone may read it.


The charter of this system is ANANKE. It binds us as it binds those we license, and it does not pass on one man's word. Not even the Founder's.


Written in 2026.


## The rooms


- [charter](https://github.com/genesis-ai-research-prime/charter) — where the charter will live, when it is adopted

- [licence-register](https://github.com/genesis-ai-research-prime/licence-register) — every grant, on the record

- [benchmarks](https://github.com/genesis-ai-research-prime/benchmarks) — certification, as it is earned

- [oak](https://github.com/genesis-ai-research-prime/oak) — the open layer

- [demos](https://github.com/genesis-ai-research-prime/demos) — proof you can run


## The co-investigators' work


**SWARM** — Raeli Savitt

- Framework: [swarm-ai-research/swarm](https://github.com/swarm-ai-research/swarm)

- GitHub: [rsavitt](https://github.com/rsavitt)

- Paper: Aiersilan & Savitt, "Soft-Label Governance for Distributional Safety in Multi-Agent Systems", Proceedings of the 2026 AAAI Fall Symposium Series — [doi.org/10.1609/aaaiss.v10i1.43409](https://doi.org/10.1609/aaaiss.v10i1.43409)


**AgentVeil Protocol** — Oleg Boiko

- Organisation: [agentveil-protocol](https://github.com/agentveil-protocol)

- SDK: [agentveil-protocol/agentveil-sdk](https://github.com/agentveil-protocol/agentveil-sdk)


## Standing on shoulders


- James Clerk Maxwell, ["On Governors"](https://doi.org/10.1098/rspl.1867.0055), Proceedings of the Royal Society of London, 1868 — the governor, first treated as mathematics.

- A. M. Turing, ["Intelligent Machinery"](https://turingarchive.kings.cam.ac.uk/unpublished-manuscripts-and-drafts-amtc/amt-c-11), report for the National Physical Laboratory, 1948 — pleasure and pain as the education of a machine. Genesis reads that signal at execution time.

- Rolf Landauer, ["Irreversibility and Heat Generation in the Computing Process"](https://doi.org/10.1147/rd.53.0183), IBM Journal of Research and Development, 1961 — information is physical; erasure pays for itself in heat.
