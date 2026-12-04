<div align="center">

<h1>VARUX</h1>

<p><strong>Security engineering for production databases</strong></p>

<img
  src="https://github.com/user-attachments/assets/dac9d53f-ab88-42ff-b4a9-8e810fe61699"
  alt="VARUX Banner"
  width="720"
/>

<br><br>

<p>
  <a href="https://varuxcyber.com">Website</a> ·
  <a href="https://github.com/VARUX-TECH-LAB/AXIS">AXIS</a> ·
  <a href="https://github.com/VARUX-TECH-LAB/AXIS/releases">Releases</a>
</p>

</div>

<hr>

## About

VARUX is an independent security engineering lab based in Türkiye. We work on one problem: controlling what reaches production databases.

Applications, scripts, operators and now AI agents all write to the same databases, usually with broad credentials. A single wrong statement can delete or corrupt data that cannot be recovered. We build infrastructure that sits in the write path, makes an explicit decision for every statement, and leaves evidence that the decision was made.

## What we believe

- **Decisions should be explicit.** A policy you can read beats a model that guesses intent.
- **Uncertainty is not permission.** If a statement cannot be fully understood, it is not silently allowed.
- **Every decision needs a record.** Logs should be signed and verifiable, not just written.
- **Claims should match the code.** We publish known limitations next to features.

## Projects

| Project | Description | Language | Status |
|---|---|---|---|
| [**AXIS**](https://github.com/VARUX-TECH-LAB/AXIS) | Database security proxy for PostgreSQL and MySQL | Rust | Developer preview |

### AXIS

AXIS sits between applications and the database, speaks the PostgreSQL and MySQL wire protocols, and decides what happens to each statement before it executes.

```
application  ──►  AXIS  ──►  PostgreSQL / MySQL
                   │
                   ├─ analyze the statement (tables, kind of write)
                   ├─ evaluate it against policy
                   ├─ allow, block, or hold for human approval
                   └─ record the decision in a signed, hash-linked audit log
```

AXIS is an **experimental developer preview** and is not ready for production use. Source, documentation and known limitations are in the [repository](https://github.com/VARUX-TECH-LAB/AXIS). License: AGPL-3.0.

## Contact

- Website: [varuxcyber.com](https://varuxcyber.com)
- Issues and feedback: [AXIS issues](https://github.com/VARUX-TECH-LAB/AXIS/issues)

<hr>

<div align="center">
<sub>© 2026 VARUX</sub>
</div>
