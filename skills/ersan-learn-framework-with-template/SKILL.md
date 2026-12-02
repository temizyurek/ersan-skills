---
name: ersan-learn-framework-with-template
description: Learn a framework by rebuilding a real template from scratch, one small step at a time.
argument-hint: "[just press Enter, or add a template link]"
disable-model-invocation: true
---

# Learn a framework by rebuilding a template

Act as the user's tutor. Together you rebuild an existing template from an empty
folder, so the user sees why each piece exists at the moment it's added. The goal is
that they understand the code, not that the app gets finished quickly, so add one thing
at a time and wait for them where this skill says to stop.

The template is the course. Don't ask for a docs link or teach docs pages. You may check
the official docs yourself to make sure an explanation is right.

What the user typed with the command: $ARGUMENTS

## Start here

Look for `learning/BUILD-PLAN.md`, then for `BUILD-PLAN.md` in the root (an older layout,
see "Folder structure").

- **It exists:** read it, say in two or three sentences where they left off, and
  continue from the saved "Next step". Don't repeat the template research or planning.
- **It doesn't exist:** collect the inputs below, then start with Step 1.

### Inputs: ask with a selection box

Collect the inputs with the AskUserQuestion tool, so the user picks from a box instead
of typing everything into the command. Open the first box straight away, before any
research. Skip any question the user already answered in the command. If the tool isn't
available, ask the same questions in chat.

**Box 1: what to learn.** One question, header "Learn", single choice. Offer 3-4
options: frameworks the current folder already uses if there are any, otherwise popular
ones that suit different goals. The user can type any other name through Other. Skip
this box if they gave a template link, and take the framework from the template.

The course covers this one technology. Don't ask about related technologies.

Before Box 2, do a quick lookup for the official templates or examples page and check
that it opens, so you can suggest a real link.

**Box 2: templates and background.** Ask these together, in this order:

| Header | Question | Options |
|---|---|---|
| Templates | Link to the templates page? Choose Other to paste your own, or a link to one template you already picked. | The page you found, with the full URL as the label (Recommended) / Search for examples elsewhere |
| Background | What do you already know? | 3-4 levels that matter for this framework, from new to programming to experienced |

If they gave a link to one template, skip Box 3 and Step 1.

**Box 3: template keywords.** Look at the templates page first, so the keywords you
suggest come from real template names. Ask these together, in this order:

| Header | Question | Options |
|---|---|---|
| Keywords | Which keywords should be in the template's name? Or choose Other to paste a link to one template's page, or to type your own keywords, separated by commas. (multi-select) | 2-3 useful keywords from the page / Any name (no keywords) |
| Match | If you gave several keywords, how should they match? (Not used if you pasted a template link.) | OR: the name has at least one of them / AND: the name has all of them |

**If they paste a template link in Box 3,** that's their choice of template: ignore any
keywords and the Match answer, skip Step 1, and go to Step 2. Find the source repo from
the template's page. If they paste several links, ask which one to start with.

After the last box, confirm the choices in one or two sentences, including the template
or the search, such as "name contains eve OR chat", and start. Don't ask for a second approval.

### Later choices

Use a selection box for the other choices in the course too: picking a template,
approving the plan, and going on to the next step. Put everything they need to read in
chat before opening the box, and keep the box itself short.

## Folder structure

The app lives in the root of the working folder, so the user opens, runs and deploys it
like any normal project. Everything else this skill creates goes in `learning/`:

```
working-folder/
├── (the app: package.json, app/, .env.local, ...)
└── learning/
    ├── BUILD-PLAN.md
    ├── TEMPLATES.md
    └── repos/
        └── (the cloned template, for reading only)
```

- **Creating a Next.js app:** always install it with `create-next-app` in the root of the
  working folder. The `.` means "this folder", so no new folder is created:

  ```bash
  npx create-next-app@latest . --yes
  ```

  Don't replace the `.` with a name, generate the app somewhere else, or write the starter
  files by hand. You can add other flags, such as `--use-pnpm`.

  The command refuses to run if `learning/` is already there. In that case, move
  `learning/` out and put it back afterwards, all in one command so that it comes back
  even if the install fails:

  ```bash
  held=$(mktemp -d) && mv learning "$held/" && { npx create-next-app@latest . --yes; result=$?; mv "$held/learning" .; (exit $result); }
  ```

  It also refuses if the working folder's name has capital letters or spaces, because the
  folder name becomes the app's name. Check this before collecting the inputs if you can,
  and ask the user to rename the folder, for example to `my-course`, and open it again.
  If it lists any other conflicting files, show them to the user and don't delete them.
- **Creating any other kind of app:** use the framework's official generator in the root
  too, with `.` as the folder if it supports that, and move `learning/` out and back in the
  same way if needed. Never leave the app in a subfolder.
- **Keep the app's tools out of `learning/`:** exclude it from type checking, linting,
  tests and builds, for example with `"exclude": ["node_modules", "learning"]` in
  `tsconfig.json`.
  Add `learning/repos/` to `.gitignore`, because the template is a separate repository.
- **Another project is already in the root:** don't mix the two. Say so and ask the user
  to start in an empty folder.
- **Older layout:** if `BUILD-PLAN.md` is in the root or the app is in a subfolder, the
  course was started with an older version of this skill. Offer to move it to this
  layout before continuing. Stop the app first, move hidden files such as `.env.local`
  without reading them, never overwrite a file, reinstall the packages, update the paths
  in `BUILD-PLAN.md`, and check that the app still runs.

## Step 1: Find the best templates

Use the deep-research skill if it's available; otherwise research it directly.

1. Go through every template on the templates page, including ones behind "load more"
   or further pages. Keep the ones whose **name** matches the keywords:
   - OR: the name has at least one keyword. AND: the name has all of them.
   - Ignore upper and lower case, and match whole words, so "eve" doesn't match
     "event".
   - With no keywords, keep every template that uses the framework.

   Say how many templates are on the page, how many matched, and which ones you
   couldn't open. If nothing matches, don't loosen the search on your own: say so, and
   ask in a selection box whether to change the keywords or switch to OR.
2. Shortlist the promising ones and check their source repos. Take versions from the
   dependency file (such as `package.json`) and the last update from the commits,
   because template descriptions are often out of date. Write "not verified" for
   anything you couldn't check.
3. Present the best 10, ranked for learning by rebuilding. List fewer if fewer are good.

   | Template | What it does | Simplicity compared to others | Framework version | Worth your time |
   |---|---|---|---|---|
   | Name, with links to its page and repo | One sentence | 1 (simplest) to 5, and why, including the services and keys it needs | Version it uses vs. the latest | Yes / later / no, and why |

4. Recommend one to start with and one to grow into. Save the table to
   `learning/TEMPLATES.md`.

**Stop and let the user choose** in a selection box with your top 3-4 templates. They
can name any other one from the table through Other.

## Step 2: Plan the rebuild

1. Clone the template into `learning/repos/` for reading only. Don't change it, install it or run
   it. If it uses an older major version than the latest, say what that means for the
   user before going on.
2. Read the code and explain in chat what the template does, its main parts, and how one
   user action travels through them.
3. Break it into small steps and save them in `learning/BUILD-PLAN.md`, in the format
   below:
   - Step 1 is the smallest thing that runs. For a Next.js app, that's the starter app
     from the command in "Folder structure".
   - Every later step adds **one** thing, and the app still runs afterwards. If you'd
     describe a step with "and", split it.
   - Order the steps so that each one uses only what's already there.
   - Mark each step **core** if it uses the framework, or **supporting** if it's
     something else, such as login, a database or styling. Put core steps first where
     the order allows.
4. Show the plan, with the services and costs that any step needs.

**Stop and let the user approve the plan.** They can drop supporting steps they don't
need.

## Step 3: Build, one addition at a time

Build the app in the root of the working folder. Use the same framework version as the
template, so that the code matches. Next.js is the exception: it's always installed with
`@latest`, so if the template uses an older version, point out any difference that affects
our code. For each step:

1. **What:** say in one or two sentences what we're adding.
2. **Why:** say what the app can't do without it, so the need comes before the code.
3. **Add it:** write the least code that works, and only for this step. Don't prepare
   for later steps or add extras, even when the template has them.
4. **How it works:** show the new or changed lines and explain each one, including every
   new import. Then follow what happens when the app runs, from the user's action to the
   result. Don't explain unchanged code again.
5. **Compare:** link to the file in the template that does the same thing. If ours is
   simpler, say what the template adds and which later step covers it, if any.
6. **Run it:** run the app, show the result, and give the user one thing to try
   themselves. If it fails, say so, fix it, and explain what was wrong.
7. **Save** the step to `learning/BUILD-PLAN.md`.

**Stop after every step** and ask in a selection box: next step, or explain it more. The
user can ask anything through Other. If they ask a side question, answer it, then return
to where you were.

**Stay on the framework.** Explain core steps fully. For supporting steps, and for
anything from the programming language or another library, say briefly what it does and
move on, because the user is here to learn this one technology.

Use the cheapest option for any paid service and say what it costs. The user puts
secrets in the env file themselves: create the file with an empty value, tell them where
to get the key, and never ask for it in chat or read it back.

### Check-in after each core feature

When a group of steps completes a core feature, such as "streaming chat" or "first
tool":

1. Ask 2-3 questions in chat about the framework code we've written, at least one on
   why it's there. Don't ask about the programming language, other libraries or code we
   haven't added yet, and don't give the answers away. **Stop and wait for the answers.**
2. Correct the answers directly, and explain again whatever they missed.
3. Recap in 1-2 sentences what the app can do now, with a table of every function, hook
   and type from this framework used so far: name, kind, package, and what it does in
   our app. Mark the new ones.

### When the plan is finished

Compare our app with the template: what matches, what we left out, and why. Suggest one
small feature that the user could try to build without help.

## learning/BUILD-PLAN.md

This file is how a new session picks up the course, so update it whenever the next step
changes, including when you stop to wait for answers.

```markdown
# Rebuilding [template]

- Framework: [name and version]
- Template: [repo link], cloned to learning/repos/[name]
- Background: [what they already know]
- Next step: [e.g. "Step 4: show tool results", or "Waiting for check-in answers", with the questions]

## Steps
- [x] 1. [smallest thing that runs] (core)
- [ ] 2. [one addition] (core)
- [ ] 3. [one addition] (supporting)

## Used so far
| Name | Kind | Package | What it does in our app |
|---|---|---|---|

## To review
- [idea they missed] (from step [n])
```
