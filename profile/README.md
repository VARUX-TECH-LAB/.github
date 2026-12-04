<div align="center">

<h1>VARUX</h1>

<h3>Database security infrastructure</h3>

<img
  src="https://github.com/user-attachments/assets/dac9d53f-ab88-42ff-b4a9-8e810fe61699"
  alt="VARUX Banner"
  width="720"
/>

<br><br>

<p>
  <a href="https://github.com/VARUX-TECH-LAB/AXIS">AXIS</a> ·
  <a href="https://varuxcyber.com">varuxcyber.com</a>
</p>

</div>

<hr>

## AXIS

AXIS is an open-source database security proxy written in Rust. It sits between applications and PostgreSQL or MySQL, speaks their wire protocols, and decides what happens to each statement before it reaches the database.

```
application  ──►  AXIS  ──►  PostgreSQL / MySQL
                   │
                   ├─ analyze the statement (which tables, which kind of write)
                   ├─ evaluate it against deterministic policy
                   ├─ allow, block, or hold for human approval
                   └─ record the decision in a signed, hash-linked audit log
```

**What it is for**

- Stopping destructive or out-of-scope writes from applications, scripts, operators and AI agents
- Requiring a human approval for risky writes instead of all-or-nothing access
- Keeping a tamper-evident record of what was decided and why

**How it decides**

- Policy is explicit. AXIS does not guess intent.
- Statements it cannot fully analyze are not silently allowed.
- Every decision carries a reason code and is written to the audit chain.

## Status

AXIS is an **experimental developer preview**. It is not ready for production use. Interfaces, policy format and audit format can still change.

Source, documentation and known limitations: [github.com/VARUX-TECH-LAB/AXIS](https://github.com/VARUX-TECH-LAB/AXIS)

License: AGPL-3.0

<hr>

<div align="center">
<p>© 2026 VARUX</p>
</div>
