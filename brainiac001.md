# ARM32 Reverse Engineering: Router Web Panel Logic Flaw & Bypass

This repository contains a detailed reverse engineering analysis and simulation of a critical logic flaw discovered in an ARM32 compiled binary (`router-web-panel.elf`). The flaw allows an unauthenticated attacker to trigger a development mode flag dynamic override in memory due to a custom input parsing loop that lacks proper access control validation.

---

## 🔍 Vulnerability Overview

- **Target Architecture:** ARM 32-bit (Little Endian)
- **Vulnerability Type:** CWE-425: Express Request Handling Logic Flaw / Insecure Direct Object Reference (IDOR)
- **Impact:** Privilege Escalation & Memory State Tampering (`dev_mode_enabled` configuration override)
- **Root Cause:** A custom, manual loop utilizing `qs_strncmp` and `strcspn` to split key-value HTTP body parameters (`devMode=1`) without checking session token or user privileges.

---

## 🛠️ Static Analysis & Assembly Breakdown

### 1. Entry Point: The Vulnerable Request Handler
The server routes requests directed to `/devices/update` through the `devices_update_handler` function located at `0x69834`. Instead of leveraging standard, framework-secured parameter extractors, it uses a custom scanning loop:

```assembly
698ac: e3a06000        mov     r6, #0
698b0: e5b84004        ldr     r4, [r8, #4]!
698c0: eb0006bf        bl      6b3c4 <_ZN4crow10qs_strncmpEPKcS1_j>