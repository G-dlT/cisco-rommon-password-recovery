# Cisco ROMMON Password Recovery Lab

Technical documentation and simulation of Cisco IOS password recovery using ROMMON mode and configuration registers.

This project was developed during my ASIR networking studies as part of a networking administration lab focused on troubleshooting and recovery procedures in Cisco environments.

---

# Overview

The documentation explains the complete password recovery process for Cisco routers using ROMMON mode and configuration register modification.

The procedure includes:
- Access through console connection
- Entering ROMMON mode
- Configuration register modification
- Startup-config recovery
- Running-config restoration
- Password reset procedure

---

# Technologies

- Cisco IOS
- ROMMON
- Cisco Packet Tracer
- Console access
- Networking troubleshooting

---

# Repository Contents

- Technical PDF documentation
- Step-by-step recovery procedure
- Console screenshots
- Recovery workflow examples

---

# Context

The procedure was initially developed in a simulated Cisco environment during my ASIR studies.

After being successfully tested on real Cisco hardware in the classroom, the documentation was later reused as teaching material for networking activities focused on router recovery and configuration management.

---

# Technical Concepts Covered

- Cisco IOS boot process
- Configuration registers
- ROMMON mode
- Startup-config vs running-config
- Console administration
- Password recovery procedures
- Basic network troubleshooting

---

# Recovery Workflow

## 1. Initial Configuration Register Verification

The initial state of the router can be verified using `show version`, where the current configuration register is displayed.

![Configuration Register](screenshots/01-show-version-config-register.png)

---

## 2. Entering ROMMON and Password Recovery Mode

The normal boot process is interrupted to access ROMMON mode.

The configuration register is then modified to `0x2142` in order to bypass the startup configuration during boot.

![ROMMON Recovery](screenshots/02-rommon-password-recovery.png)

---

## 3. Recovering the Previous Configuration

Once the router boots without loading the startup configuration, the original configuration can be recovered manually using:

```bash
copy startup-config running-config
```

This restores the saved configuration into memory while still allowing password recovery and administrative modifications.

![Startup Configuration Recovery](screenshots/03-recovery-startup-config.png)

After loading the startup configuration into the running configuration, the administrator can inspect the existing configuration using commands such as:

```bash
show startup-config
```

At this stage it is also possible to directly modify the active configuration, reset passwords or apply any required changes before saving the updated configuration back to startup-config.

---

## 4. Restoring the Normal Configuration Register

After completing the recovery procedure, the normal boot behavior is restored by configuring the register back to `0x2102`.

![Restore Config Register](screenshots/04-change-config-register.png)

---

## 5. Saving the Updated Configuration

Finally, the recovered and modified running configuration is saved back into startup-config so the router boots normally on the next restart.

![Save Configuration](screenshots/05-copy-running-conf-to-startup-conf.png)

---

# Educational Purpose

This repository is intended for educational and laboratory environments focused on networking administration and Cisco IOS recovery procedures.

---

# Author

Guillermo J. De La Torre Aguilera

System Administrator & Backend Developer

- LinkedIn:
  https://www.linkedin.com/in/guillermo-j-de-la-torre-aguilera-2b521b253/

