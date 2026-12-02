# Ersan's skills

Skills for [Claude Code](https://code.claude.com/docs) that teach you a framework, library or SDK while you build a small app with it.

```bash
npx skills add temizyurek/ersan-skills
```

The installer shows you the skills with a short description of each. Pick one, several or all of them, then choose whether to install them for the current project or for all your projects.

## Skills

| Skill | What it does |
|---|---|
| [`ersan-learn-framework-with-docs`](skills/ersan-learn-framework-with-docs/SKILL.md) | Learn a framework from its official docs, page by page, with a small app and a quiz after every page. |
| [`ersan-learn-framework-with-template`](skills/ersan-learn-framework-with-template/SKILL.md) | Learn a framework by rebuilding a real template from scratch, one small step at a time. |

**Which one should I use?** Choose the docs skill to cover a framework thoroughly, in the order its docs teach it. Choose the template skill to see how a real app is put together and learn each part as you need it.

### ersan-learn-framework-with-docs

Claude becomes your tutor and takes you through the official documentation.

1. You choose the framework, the docs link and your experience level.
2. Claude lists every docs page and builds the smallest working app with you.
3. For each page, Claude explains it, connects it to your app and adds code where it makes sense.
4. You answer a short quiz based only on the docs. Claude corrects your answers and comes back to anything you missed.

### ersan-learn-framework-with-template

Claude picks apart an existing template and rebuilds it with you from an empty folder.

1. You choose the framework and your experience level, then give a template link or search a templates page by keyword.
2. If you searched, Claude compares up to 10 templates and recommends one to start with.
3. Claude plans the rebuild in small steps for you to approve.
4. For each step, Claude explains what is being added, why it's needed and how it works, then runs the app.
5. After each main feature, you answer a few questions about the code you've built.

## Install

You need [Claude Code](https://code.claude.com/docs), [Git](https://git-scm.com) and [Node.js](https://nodejs.org) 22.20 or later.

**Choose from a menu:**

```bash
npx skills add temizyurek/ersan-skills
```

1. If `npx` asks to install the `skills` package, type `y`. That's the installer.
2. Move with the arrow keys and press Space to select skills. To select everything, choose **All Ersan Skills**. Press Enter to confirm.
3. If it asks which agents to install to, choose Claude Code. These skills are written for it.
4. Choose whether to install for this project or globally.

**Install one skill:**

```bash
npx skills add temizyurek/ersan-skills --skill ersan-learn-framework-with-docs -a claude-code
```

**Install several skills:** repeat `--skill` for each one.

```bash
npx skills add temizyurek/ersan-skills --skill ersan-learn-framework-with-docs --skill ersan-learn-framework-with-template -a claude-code
```

**Install all skills:**

```bash
npx skills add temizyurek/ersan-skills --skill '*' -a claude-code
```

### Project or global

| | Where the skills work | How |
|---|---|---|
| **Project** | Only in the folder where you run the command | Choose "Project" when asked |
| **Global** | In all your projects | Choose "Global" when asked, or add `-g` to the command |

Global is usually the better choice for these skills, because you start each course in a new, empty folder.

## Use

1. Create an empty folder for your course. Use lowercase letters and no spaces, such as `my-course`, because some project generators reject other names.
2. Start a new Claude Code session in that folder.
3. Type one of these commands and press Enter. Claude asks for everything else.

```text
/ersan-learn-framework-with-docs
```

```text
/ersan-learn-framework-with-template
```

You can also add a link to a docs page or a template after the command.

The app is created in your folder, and the course notes go in `learning/`:

```text
my-course/
├── (your app)
└── learning/
    ├── PROGRESS.md      docs skill: pages, quiz results and next step
    ├── BUILD-PLAN.md    template skill: build steps and next step
    ├── TEMPLATES.md     template skill: the templates it compared
    └── repos/           template skill: the original template, for reading
```

**To continue later,** open the same folder in a new session and run the same command. Claude picks up where you stopped.

**API keys:** some frameworks need a key for a paid service. Claude tells you the cost and where to get the key, and you add it to the env file yourself. Don't paste keys into the chat.

## Update or remove

Add `-g` to these commands if you installed the skills globally.

Update a skill:

```bash
npx skills update ersan-learn-framework-with-docs
```

Remove a skill:

```bash
npx skills remove ersan-learn-framework-with-docs
```

Start a new Claude Code session after installing, updating or removing a skill.

## License

[MIT](LICENSE)
