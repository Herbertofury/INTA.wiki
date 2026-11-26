# INTA Computer Services

## Every fix starts here.

The shared field guide for diagnosing, repairing, recovering, and maintaining computers. Start with the job, choose the right tool, follow a repeatable procedure, and verify the result before handoff.

**[Repository & tools](https://github.com/Herbertofury/INTA)** · **[Rescue releases](https://github.com/Herbertofury/INTA/releases)** · **[Existing rescue catalog](https://github.com/Herbertofury/INTA/blob/main/docs/tools.md)**

### The technician workflow

| Stage | What to capture | What good looks like |
| --- | --- | --- |
| Understand | Symptoms, scope, last known good state, recent changes | A reproducible problem and agreed outcome |
| Protect | Backup status, drive health, encryption recovery access | Data protected before a repair changes it |
| Diagnose | Logs, resource use, hardware health, network path | Evidence points to a specific cause |
| Repair | One scoped change with a rollback path | The original symptom is gone |
| Verify | Repeat the original task, restart when appropriate, check protection and backup | The fix survives a real user workflow |
| Handoff | Work completed, remaining risks, recovery location, next action | Another technician can continue without rediscovery |

### Pick the right environment

- **Running Windows:** use Windows-native diagnostics, remote support, endpoint protection, and application repair tools.
- **Windows Recovery Environment:** use the official Windows recovery environment for Windows startup and component repair.
- **INTA Rescue:** boot the separate Linux desktop for offline inspection, hardware diagnostics, disk imaging, and file recovery.
- **A known-clean workstation:** prepare media, inspect suspicious files, and obtain current official tools.

### Keep the kit current

Download from the original publisher. Check the operating system and architecture, the publisher signature or published checksum, and whether the tool is appropriate for the job. A freshly downloaded boot image can contain older bundled utilities; consult its package manifest. Review a new release before adopting it across client systems.

### Public knowledge, private service records

This public wiki contains general procedures and tool guidance. Keep passwords, recovery keys, customer identities, unattended-access details, and case evidence in the approved private service record.

---

Maintained by **INTA Computer Services**. Source content lives in the INTA repository so the field guide and offline hub can evolve together.