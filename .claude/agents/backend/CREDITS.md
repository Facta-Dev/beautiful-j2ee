# Credits

`robustness-reviewer` is adapted from the ei2 agents package `aap-robustness`
(methodology: **Agentic Architecture — Robustness & Fault Tolerance**, chapter 7
of the Agentic Architectural Patterns reference: watch-dog timeouts, retry with
backoff, checkpointing, sandboxing, rate limiting, dead-letter handling). The
reliability framing — faults bounded, observable and recoverable — is informed
by the ei2 package `gar-component-spine` (methodology: **Architectural Patterns —
Full Reference**).

Facta-Dev customized the methodology for
[beautiful-j2ee](https://github.com/Facta-Dev/beautiful-j2ee) from
https://facta.dev/products/ei2: the five-level maturity ladder and the four
failure seams (effects, hangs, recovery, containment) are re-anchored to the
pack's playbook (`PLAYBOOK_JAVA_J2EE.md` §5–§10, §12, §14) and its JTA/outbox/
JMS vocabulary, and the output contract follows this pack's `j2ee-review`
report shape (severity, file:line, rule, smallest fix).

Upstream copyright: MIT License, (c) 2026 Facta Knowledge Database (ei2 agents
packages, `@facta/aap-robustness`).

MIT License

Copyright (c) 2026 Facta Knowledge Database

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
