# Calculator Verification Protocol (CVP)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="https://app.devin.ai/attachments/c058eb06-6d13-4c56-ac41-8b76869a22fe/logo-light.svg" alt="CVP" width="240">
  </picture>
</p>

<p align="center">
  <strong>Make computational results inspectable, reproducible, and traceable—for people and AI agents.</strong>
</p>

<p align="center">
  <a href="https://www.cvp.dev">Website</a> |
  <a href="https://www.cvp.dev/protocol">Specification</a> |
  <a href="https://www.cvp.dev/schema">Schema</a> |
  <a href="https://www.cvp.dev/errata">Errata</a> |
  <a href="https://www.cvp.dev/packs">Replay packs</a>
</p>

The Calculator Verification Protocol (CVP) is an open protocol for evidence-based calculation. A calculator that conforms to CVP publishes a versioned Evidence Manifest: what was tested, against which independent references, under which numerical policy, and which production version the evidence is bound to. Anyone can inspect that evidence and replay the public cases.

> **Status:** CVP is `1.0.0-proposed`, not Stable. A CVP Evidence Manifest is not third-party certification.

## Getting Started

- Read the [Specification](https://www.cvp.dev/protocol), the sole normative source
- Follow the [Quick guide](https://www.cvp.dev/guide) for profiles, status fields, and scope
- Validate Evidence Manifests against the [JSON Schema](https://www.cvp.dev/schema) and its counterexamples
- Replay [public packs](https://www.cvp.dev/packs) offline with [cvp-cli](https://github.com/CVPDEV/cvp-cli)
- Try the [verification demo](https://www.cvp.dev/runner) in your browser

## Case study

- [calculatorx.com](https://calculatorx.com) — a calculator site built following CVP

## Contact

Questions, implementation feedback, and reports of specification ambiguities: [hi@cvp.dev](mailto:hi@cvp.dev)
