# App Ideas

[Türkçe](README.tr.md)

![App Ideas suggests new app features and ideas for apps to build.](./App-Ideas-EN.jpg)

App Ideas is a skill for ChatGPT, Claude, and Codex. It suggests features for an existing app or gives you ideas for an app to build from scratch. It offers three suggestions by default and responds in the language you use.

## Try it

| What you want | What to type after selecting the skill |
| --- | --- |
| Features for an existing app | `Notmod` or `Review the quick-note screen in my app and suggest two features for it.` |
| Ideas for a new app | `From scratch` or `From scratch, suggest offline apps for travelers.` |

For an existing app, give the skill access to your project, share a screenshot, or describe a screen. If you give it only a name, it can check official sources for a recognizable app or ask what your private app does. With project access, it reviews the relevant files before suggesting changes.

For a new app, you can start with just `From scratch` (or `Sıfırdan` in Turkish). Each idea describes who would use it, when they would open it, and what to build in the first version.

## Install and use

- To use **Claude**, open [SKILL.md](.agents/skills/app-ideas/SKILL.md) on GitHub and choose **Download raw file**. In Claude, open **Plugins → Skills → Add**, select the upload option, and choose the downloaded file. Select **Try in chat** or type `/app-ideas` in a chat.
- In **ChatGPT**, once the skill is installed, open **Plugins → Skills → App Ideas → Try in chat**. You can also type `@App Ideas` in a chat and select it if it appears.
- For **Codex**, copy the [.agents/skills/app-ideas](.agents/skills/app-ideas) folder into the same location in your project. In a project session, select `$app-ideas` and enter your request.

Both modes were tested on Claude Free with the earlier Turkish-named version. The skill runs in your existing assistant session and requires no API key or separate server. Your assistant’s usage limits apply.
