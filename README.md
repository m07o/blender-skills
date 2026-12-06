# Blender Skills Hub (`m07o/blender-skills`)

Unified collection of **127 open-source Blender Agent Skills** for **Blender MCP**, **Google Antigravity**, **Claude Code**, **Cursor**, and **Codex**.

## Included Collections

| Folder | Source Repository | Skills | Best For | License |
| :--- | :--- | :---: | :--- | :---: |
| `arjun988/` | [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | **94** | Full Blender MCP production pipeline (rigging, animation, lighting, camera, reference matching, styles) | MIT |
| `el4cteo/` | [EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills) | **28** | Rigify, facial shapekeys, clothing, PBR, animation, asset QA *(built for Blender 5.2+; adapt `bpy` calls if using 3.6 LTS)* | MIT |
| `oh-ashen-one/` | [oh-ashen-one/blender-agent-skills](https://github.com/oh-ashen-one/blender-agent-skills) | **5** | Isolated MCP sessions, staged scene builds, rig verification, visual gating | MIT |

## Quick Usage

Clone this repository and copy only the specific skills you need into your agent's skills folder (e.g., `.agent/skills/`, `.claude/skills/`, or `.cursor/skills/`) to keep context lean:

```bash
git clone https://github.com/m07o/blender-skills.git
```

### Recommended Starter Set for Character Animation (Blender 3.6 LTS)
- `arjun988/skills/rigging/`
- `arjun988/skills/animation/`
- `arjun988/skills/camera-cinematography/`
- `oh-ashen-one/blender-rig-verification/`
- `oh-ashen-one/concept-target-visual-gate/`
- `el4cteo/skills/blender-asset-qa/` *(instruct your agent to use Blender 3.6 LTS `bpy` API)*

---
*All original licenses and READMEs are preserved inside each collection's subfolder.*
