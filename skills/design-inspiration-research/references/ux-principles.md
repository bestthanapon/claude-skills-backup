# UX/UI Principles Reference

Use this library to identify and articulate principles present in discovered designs. When writing notes for each inspiration item, reference these by name so they can be linked to the Notion Knowledge Base.

---

## Gestalt Principles

Visual perception rules explaining how humans group elements.

| Principle | What it means | Signs in a design |
|-----------|---------------|-------------------|
| **Proximity** | Elements close together are perceived as related | Grouped buttons, card layouts, form field + label pairing |
| **Similarity** | Elements that look alike seem to belong together | Consistent icon style, repeated color coding by category |
| **Continuity** | The eye follows lines and curves naturally | Horizontal scroll carousels, progress steps in a line |
| **Closure** | The mind completes incomplete shapes | Partially visible cards hinting "scroll for more", cropped images |
| **Figure-Ground** | Elements are perceived as either foreground (figure) or background | Modals, overlays, elevated cards with shadow |
| **Common Fate** | Elements moving together appear to belong together | Parallax scrolling, grouped animations |
| **Symmetry** | Symmetrical layouts feel stable and balanced | Centered hero sections, balanced two-column layouts |

---

## Nielsen's 10 Usability Heuristics

Jakob Nielsen's foundational rules for interface design.

| # | Heuristic | Signs in a design |
|---|-----------|-------------------|
| 1 | **Visibility of System Status** | Loading spinners, progress bars, "Saving..." indicators |
| 2 | **Match Between System and Real World** | Language users already know, familiar icons, real-world metaphors |
| 3 | **User Control and Freedom** | Undo, cancel buttons, back navigation, "Edit" after confirmation |
| 4 | **Consistency and Standards** | Same button styles throughout, platform conventions followed |
| 5 | **Error Prevention** | Confirmation dialogs, disabled submit until form is valid, inline validation |
| 6 | **Recognition Over Recall** | Visible options vs. requiring memorization; autocomplete; breadcrumbs |
| 7 | **Flexibility and Efficiency of Use** | Shortcuts, gestures, saved preferences for power users |
| 8 | **Aesthetic and Minimalist Design** | Only essential information shown; no decorative noise |
| 9 | **Error Recovery** | Clear error messages with solutions, not just "Error 500" |
| 10 | **Help and Documentation** | Tooltips, inline help, empty state instructions |

---

## Cognitive Laws

Psychological laws with direct UI implications.

### Fitts's Law
Larger targets and closer placement reduce time to click/tap. Look for: large primary CTAs, thumb-reachable bottom navigation on mobile, fat tap targets on touch interfaces.

### Hick's Law
More choices = longer decision time. Look for: simplified menus, progressive disclosure (show only what's needed now), curated recommendations instead of full catalogues.

### Miller's Law
Working memory holds ~7±2 items. Look for: pagination, chunked onboarding steps, grouped navigation items, form sections.

### Jakob's Law
Users spend most time on other sites and expect yours to work the same way. Look for: conventional navigation placement, familiar icon meanings, standard checkout flows.

### Peak-End Rule
People judge experiences by their peak moment and how they end. Look for: delightful success screens, celebration animations after completing a key action, thoughtful empty states.

### Zeigarnik Effect
People remember incomplete tasks better than completed ones. Look for: progress indicators, profile completion bars, streak tracking.

---

## Visual Design Principles

### Visual Hierarchy
Controlling what the eye sees first through size, weight, color, and position. Look for: clear primary/secondary/tertiary information structure, dominant headlines, muted supporting text.

### F-Pattern and Z-Pattern Reading
F-pattern: users scan headlines left-to-right then drop down left (common for content-heavy pages). Z-pattern: eyes follow a Z shape (common for landing pages with few elements). Look for: key content placed at scan points.

### Whitespace (Negative Space)
Empty space improves readability and focus. Look for: generous padding, breathing room around important elements, content that doesn't feel cramped.

### Color Theory in UI
- **Contrast**: ensures readability (WCAG AA requires 4.5:1 for text)
- **Semantic color**: red=error/danger, green=success, yellow=warning
- **Brand color as accent**: draws attention to primary actions

### Typography Hierarchy
Consistent type scale creates visual rhythm. Look for: distinct heading sizes, consistent body text, deliberate use of weight and style.

---

## Interaction & Motion Patterns

### Affordances
Visual cues that suggest how something is used. Look for: button-like shapes that invite clicking, drag handles that invite dragging, underlined text that invites clicking.

### Feedback & Response
Every action should have a visible response. Look for: button press states, form submission confirmations, animation after swipe.

### Progressive Disclosure
Show only what the user needs right now; reveal complexity on demand. Look for: "Show more" toggles, accordion menus, multi-step forms, wizard flows.

### Skeleton Screens
Placeholder content shapes while real content loads — reduces perceived wait time compared to spinners. Look for: grey rectangles mimicking layout before content appears.

### Empty States
What users see when there's no content yet. Good empty states: explain why it's empty, suggest next action. Look for: illustrated empty states with a clear CTA.

### Onboarding Patterns
- **Progressive onboarding**: teach features in context as user encounters them
- **Tooltips / coach marks**: highlight UI elements with explanations
- **Welcome screens**: upfront value proposition before showing the app

### Microinteractions
Small, contained moments of interaction: toggle animations, like-button pulse, pull-to-refresh animation. Reinforce feedback and make the app feel alive.

---

## Common Mobile-Specific Patterns

| Pattern | Description |
|---------|-------------|
| **Bottom navigation** | Primary nav at thumb-reach zone |
| **Swipe gestures** | Horizontal for cards/tabs, vertical for scroll, diagonal for dismiss |
| **Pull-to-refresh** | Familiar mobile refresh pattern |
| **Sticky CTA** | Action button fixed at bottom of scroll content |
| **Bottom sheet** | Partial-screen modal that slides up, preserving context |
| **Tab bar** | 3–5 core destinations at bottom |

---

## How to Use This Reference

When writing notes for a design item:
1. Look at the design and ask: what makes this work?
2. Match it to 1–3 principles from this library
3. Write specifically: "uses Gestalt Closure — the partially visible cards at the edge signal that more content is scrollable"
4. Use the principle name exactly as listed here so it can match the Notion Knowledge Base entry
