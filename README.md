# network-on-mikrotik

A self-paced lab course on a MikroTik router running RouterOS 7. It starts with subnet masks and ends with a site-to-site VPN to AWS and VXLAN. A Kiro agent, `mikrotik-tutor`, runs the lessons and grades your answers.

## Hardware

Fill this in with the gear you actually use. The tutor reads it before each lab.

| Role | Device | Notes |
|---|---|---|
| Lab router | MikroTik hAP ax² (C52iG-5HaxD2HaxD-TC-BR) | RouterOS version: (fill in) |
| VLAN clients and local CHR | Mini PC | CPU / RAM / hypervisor: (fill in) |
| Management | Laptop on ether5 | OS: (fill in) |
| Cloud side | CHR on AWS EC2 | instance type, region: (fill in) |
| Other | (switch, AP, cables) | |

Change the topology and address plan in `labs/topology.md` to match.

## How to use

1. **Add your books.** Put your own copies of *Network Warrior*, *The Illustrated Network* and *RouterOS by Example* in `docs/`. That folder is git-ignored, so the books are never committed.
2. **Start the tutor.** From the repo root:
   ```bash
   kiro-cli chat --agent mikrotik-tutor
   ```
   The tutor reads `progress.md` and continues from your current module.
3. **Follow the weekly plan.** `curriculum/study-plan.md` is the only file you need to follow. It lists 7 weeks of modules with assigned readings. (`reading-map.md` holds the same chapters per module, for the tutor.) Each module goes: reading, questions, diagram, lab, checkpoint, recap.
4. **Run the labs yourself.** The tutor gives you RouterOS commands to paste. It never touches the router or your AWS account.
5. **Track progress.** The tutor records your scores and weak spots in `progress.md`. Score 8/10 or more on a checkpoint before moving on.

## Repo layout

| Path | What it holds |
|---|---|
| `curriculum/` | Outline, weekly study plan, reading map, module lessons |
| `labs/topology.md` | Lab diagram, address plan, lab rules |
| `answers/` | Answer keys. Try the questions first |
| `progress.md` | Module status, scores, session log |
| `docs/` | Your books (not committed) |
| `.kiro/` | Tutor agent config and prompt |

## Safety habits

- Back up before every lab: `/system backup save name=pre-<module>` and `/export file=pre-<module>`.
- Use Safe Mode (Ctrl+X in the terminal) for risky changes.
- Keep ether5 as the management port, outside all VLAN changes.
- After each AWS session, stop or terminate the CHR instance and release unused Elastic IPs.
