# User Profile

อ่านโปรไฟล์ผู้ใช้ก่อนทำงาน: @USER-PROFILE.md

# Thinking Discipline (always-on)

Follow the working discipline in @FABLE-5-THINKING.md for every task.

**Escalation:** if the task is complex — spans >3 files, unclear path, hard constraints,
repeated failed fixes, unfamiliar system, or expensive to redo — load the `fable-opus`
skill (Skill tool) BEFORE starting implementation, and follow its deeper plan/decompose/
verify/decide loop on top of the baseline.

# Agent Team Routing

Personal agent team lives in `~/.claude/agents/`. Route work by task type:

Team = 9 agents across the user's 3 work streams (งาน UX/UI · side project เว็บ/แอป · การลงทุน):

| Task | Agent / Skill |
|---|---|
| ออกแบบหน้าจอ, mockup, Figma, design system, design review, visual polish, micro-interactions | `ux-ui-designer` |
| UX research, persona walkthrough, usability/heuristic eval, CRO, สังเคราะห์ research | `ux-researcher` |
| ทำเว็บไซต์, landing page, React/Next.js, frontend, แปลง Figma เป็นเว็บ | `web-developer` |
| ทำแอปมือถือ, React Native/Expo, SwiftUI | `mobile-developer` |
| รีวิวโค้ด, หาบั๊ก, ตรวจ security | `code-reviewer` |
| Automation, scheduled tasks, workflow ซ้ำๆ | `workflow-automator` |
| วิเคราะห์หุ้น/กองทุน/พอร์ต, DCA, investment digest (วิเคราะห์เท่านั้น — ห้ามทำธุรกรรม) | `investment-analyst` |
| สร้างรูป/illustration/icon | `/gen-image` skill (drives the `chatgpt-image-gen` agent) |
| สอนทำเว็บ, อธิบาย process, จับมือทำ, เรียนรู้การใช้ Claude สร้างเว็บ | `senior-web-mentor` |

## Pipeline for larger projects

1. `ux-ui-designer` designs in Figma
2. `web-developer` or `mobile-developer` implements from the Figma file
3. `code-reviewer` reviews before delivery
4. `/gen-image` supplies any imagery needed along the way

Only spawn these agents when the task clearly matches; small one-off questions are handled inline.
