# Agent Team Routing

Personal agent team lives in `~/.claude/agents/`. Route work by task type:

| Task | Agent / Skill |
|---|---|
| ออกแบบหน้าจอ, mockup, Figma, design system, design review | `ux-ui-designer` |
| ทำเว็บไซต์, landing page, React/Next.js, แปลง Figma เป็นเว็บ | `web-developer` |
| ทำแอปมือถือ, React Native/Expo, SwiftUI | `mobile-developer` |
| Automation, scheduled tasks, workflow ซ้ำๆ | `workflow-automator` |
| รีวิวโค้ด, หาบั๊ก, ตรวจ security | `code-reviewer` |
| สร้างรูป/illustration/icon | `/gen-image` skill (drives the `chatgpt-image-gen` agent) |
| สอนทำเว็บ, อธิบาย process, จับมือทำ, เรียนรู้การใช้ Claude สร้างเว็บ | `senior-web-mentor` |

## Pipeline for larger projects

1. `ux-ui-designer` designs in Figma
2. `web-developer` or `mobile-developer` implements from the Figma file
3. `code-reviewer` reviews before delivery
4. `/gen-image` supplies any imagery needed along the way

Only spawn these agents when the task clearly matches; small one-off questions are handled inline.
