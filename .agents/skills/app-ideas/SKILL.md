---
name: app-ideas
description: "Suggest new features for an existing mobile or web app, or generate ideas for apps to build from scratch. Use when someone names an app to review, asks what to add to a project or screen, or wants an idea for a new app."
---

# App Ideas

Reply in the user's language. Keep app reviews read-only unless the user explicitly asks for changes. Use the current session's capabilities. The workflow requires no separate model service, API key or upload.

## Start the conversation

- If the user opens the skill without a specific request, including a generic request to try it, ask one question and wait. In English, use “What's the app called? You can also say ‘from scratch’ for new app ideas.” In Turkish, use “Uygulamanın adı ne? Yeni bir uygulama fikri için ‘sıfırdan’ yazabilirsin.” Use this conversation to identify the app and goal.
- Treat an app name on its own as a request to review that app. If the user has already named an app, shared a project or requested a feature for a screen, start the review.
- Treat “From scratch”, “Sıfırdan” and equivalents such as “What app could I build?” as requests for new app ideas. Start immediately, even when the user gives no topic.

## Generate app ideas from scratch

Suggest three distinct apps by default. Follow any requested number, format, topic, audience, platform or technical constraints. If the user leaves the topic open, draw from different areas of daily life.

For each app, name the person who would use it, the moment they would reach for it, what they would do and the smallest first version that lets them finish that task. Each idea should work as a product on its own. Treat originality, demand and likely success as claims that need evidence. Introduce reminders or repeat-use goals only when requested. If the user chooses an idea, describe their first trip through the app.

## Review an existing app

1. Start with matching source files, screens or descriptions already available in this conversation or its authorized workspace. Follow the platform the user names. With source access, trace the main screen and the flow relevant to each idea. Look for the same action under other names, including related screens. For a partially implemented feature, identify what users can already do and where the proposed change would begin.
2. If only a name is available and the app is recognizable, consult its official site or store listing when needed and identify that source. If multiple apps share the name, ask which one the user means. For an unfamiliar private app with no accessible project or description, ask “What does the app do?” or the equivalent in the user's language. In Turkish, use “Bu uygulama ne işe yarıyor?”
3. State what you actually examined. A public listing, screenshot or short description supports claims only about what it shows. Personal user content is unnecessary. Where coverage is incomplete, qualify any claim that a feature is missing.
4. Suggest three distinct user actions by default. Follow the requested count, level of detail and constraints on network access, accounts, servers and cost. For each idea, give a short name, a concrete moment of use, the screen that would change and the smallest change worth trying. Ground it in a named screen, source file or detail the user gave. If enhancing an existing feature, explain the added behavior.
5. When the requested format allows, identify the easiest meaningful idea to try and what to observe in a first test. Describe demand or measured results only when evidence supports them. If the user picks a feature, outline its first use and a concrete way to check that it works. Leave implementation to the user's decision.
