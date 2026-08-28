# R, RStudio Server and Claude Code, in a browser

A GitHub Codespaces environment that gives you a full Linux machine running R,
RStudio Server, Quarto, Git and Claude Code, reached entirely through a browser.
You install nothing on your own computer.

It exists for students whose own machine cannot run the software: a Chromebook, a
tablet, a locked-down work laptop, or a computer that IT will not let you install
on.

> **This is the generic base repository.**
>
> If you are a student, you are probably in the wrong place. Use the link your
> instructor gave you for your course, which points at a copy of this repository
> set up for that course's packages. Starting here will work, but you will be
> missing whatever your course adds.
>
> If you are an instructor setting up a course, see
> [For instructors](#for-instructors) at the bottom.

---

# For students

## What you get

A Linux computer in the cloud, running:

| | |
|---|---|
| **R** | the statistical language your analysis runs in |
| **RStudio Server** | the same RStudio you would install locally, in a browser tab |
| **Quarto** | for rendering documents |
| **Git** | for version control, already connected to your repository |
| **Claude Code** | the AI coding agent, in the terminal |

RStudio and Claude Code work on **the same files**. There is one copy of
everything, and both tools see it.

## Before you start

You need three things:

1. **A GitHub account.** Free is enough to begin. If you are a student at an
   accredited school, apply for [GitHub Education](https://github.com/settings/education/benefits)
   as well, which increases the free monthly allowance.
2. **A Claude subscription of your own.** Claude Code requires a paid plan; the
   free plan will not work. Your course syllabus has the details and the cost.
3. **A browser.** That is the whole list of software you install.

## Getting started

### 1. Make your own copy

At the top of this repository, click **Use this template**, then
**Create a new repository**.

In the **Owner** dropdown, choose **your own account**. Give it a name. Create it.

> Do not click "Open in a codespace" from that menu. It skips creating a
> repository, and you will have nowhere to save your work.

You now own a repository. Everything from here happens in **your** copy, not in
your instructor's.

### 2. Start the environment

In your new repository, click the green **Code** button, then the **Codespaces**
tab, then **Create codespace on main**.

The first build takes several minutes. It is installing R and about forty
packages. You only wait this long once.

### 3. Open RStudio

**RStudio should open by itself in a new tab.** There is no password. That is
expected, and the next section explains why.

Two things to know before that happens:

**You will see VS Code first, and that is normal.** GitHub always opens its own
editor when a codespace starts. There is no way to change that. RStudio opens
beside it, in its own tab. You can ignore the VS Code window, or keep it for the
Terminal, which is where you run Claude Code.

**Bookmark the RStudio tab.** Its address looks like
`https://something-8787.app.github.dev`, and it keeps working for as long as that
codespace exists. Next time, start the codespace first, then use your bookmark.
The bookmark alone will not wake a stopped codespace.

**If RStudio does not open:**

- Wait. If the build is still running, nothing is listening yet. **The first
  build takes half an hour or more.** See "How long the first build takes" below.
- Your browser may have blocked the pop-up. Look for a blocked-popup icon in the
  address bar.
- Open it by hand: find the **PORTS** tab next to the terminal at the bottom,
  find the row labelled **RStudio IDE** on port **8787**, and click the globe
  icon, **Open in Browser**.
- If port 8787 is not listed at all, open the Command Palette with
  `Ctrl/Cmd + Shift + P`, type "Rebuild", and choose
  **Codespaces: Rebuild Container**.

### How long the first build takes

**Between half an hour and three quarters of an hour.** This is measured, not a
guess, and it is the worst part of using this environment.

The machine is compiling about forty R packages from source. There is no useful
progress bar. It is not stuck.

Start it well before you need it. Once built, opening it again takes seconds, and
you only pay this cost once unless you rebuild the container.

### 4. Leave port 8787 set to Private

In the PORTS tab, the **Visibility** column for port 8787 says **Private**. That
is how it starts. **Change nothing.**

Private means only you can reach it. RStudio here has no password of its own, so
that setting is the only thing protecting it.

If you set it to Public, anyone who has the link can open your RStudio without
signing in. RStudio includes a Terminal, so that is not just someone seeing your
plots. It is a working command line on your machine, with your files and your
saved logins on it.

If you want to show someone your work, push it to GitHub and send them that link
instead.

### 5. Check that everything works

In RStudio, open `smoke-test.qmd` and click **Render**.

A document should appear with a plot in it. That confirms R, Quarto, RStudio and
the graphics stack are all working. Delete the file afterwards.

If you prefer to check by hand, open the Terminal and run any of:

```bash
R --version
quarto --version
claude --version
```

### 6. Start Claude Code

In the **Terminal** at the bottom of the Codespaces window, type:

```bash
claude
```

The first time, it will ask you to sign in and print a URL. Open that URL in a new
browser tab, approve the sign-in, and copy the code it gives you back into the
terminal.

You are signing in with **your own** Claude subscription. Nobody else's account is
involved and nothing is billed to your instructor.

### 7. Where your files live

Everything is in `/workspaces/` followed by your repository name. That is the
folder RStudio opens in, and the same folder Claude Code reads and writes.

Edit a file in RStudio and Claude Code sees the change. Ask Claude to change a
file and it appears in RStudio. There is one copy.

### 8. Installing a package the course did not include

Both of these work, in the R console:

```r
install.packages("somepackage")
pacman::p_load(somepackage)
```

Packages you install are kept. They survive stopping and restarting, and they
survive a container rebuild, because they are stored in a directory that persists.

### 9. Saving your work

Your work is not saved to GitHub until you commit and push it.

In RStudio's **Git** tab: tick the files, click **Commit**, write a message,
click **Commit**, then click **Push**.

Or in the Terminal:

```bash
git add .
git commit -m "what I did"
git push
```

Get into the habit of pushing at the end of every session.

### 10. Stop the codespace when you finish

This one matters. **You are charged for time the codespace is running**, out of a
monthly allowance, whether or not you are typing.

Go to [github.com/codespaces](https://github.com/codespaces), find yours, and
choose **Stop codespace**.

It also stops itself after 30 minutes of inactivity, but 30 minutes of your
allowance is 30 minutes.

### 11. Coming back

Return to [github.com/codespaces](https://github.com/codespaces) and open the same
one. Your files, your installed packages and your Claude sign-in are all still
there.

Create a **new** codespace only if you want to start clean. Each one you keep uses
storage from your allowance.

### 12. If you delete the codespace

Gone: anything you did not push, any package you installed, and your Claude
sign-in.

Kept: everything you pushed to GitHub.

This is the argument for pushing often.

## Troubleshooting

**The smoke test will not render.** This is the most useful thing to report.
Send your instructor the error message and the output of the first chunk in
`smoke-test.qmd`.

**The build failed.** Open the build log the error links to and read the last
twenty lines. If it says `Failed to install Node.js and npm`, that is a known
case with a known fix; send it to your instructor.

**RStudio is gone after restarting.** Rebuild the container: Command Palette,
`Ctrl/Cmd + Shift + P`, "Rebuild", **Codespaces: Rebuild Container**.

**`claude: command not found`.** Open a fresh terminal first. If it persists,
rebuild the container.

**"You have used all of your included usage."** You have hit the monthly
allowance. You can wait for it to reset at the start of your next billing month,
or export your work to a branch so nothing is lost. Tell your instructor either
way, because there are other options.

---

# For instructors

## The three tiers

This repository is the **generic base**. Students should never use it directly.

```
  rstudio-claude-codespace        this repo, template enabled
            |
     Use this template            you, once per course
            |
  <course>-codespace              course copy, template enabled
            |
        students                  one repository each
```

Only three things differ between the base and a course copy: the **R package
list** in `devcontainer.json`, the **smoke test**, and the **course name** at the
top of this README. Everything else is identical.

## Setting up a course

1. From this repository, click **Use this template** and create
   `<course>-codespace` under your own account.
2. Edit the `packages` list in `.devcontainer/devcontainer.json`.
3. Adjust `smoke-test.qmd` if you want it to show something recognisable.
4. Replace the banner at the top of this README with your course's name.
5. **Settings > General > tick "Template repository".** A repository created from
   a template is not itself a template until you do this. Students cannot
   generate from it otherwise.
6. Create one throwaway repository from the course copy, build a codespace, and
   confirm it works before you hand out the link.

Do not skip step 6 on the grounds that the base was tested. The package list is
what changed, and the package list is what fails.

## Updating

Repositories created from a template have **unrelated histories**. Nothing
propagates:

- A change here does not reach your course copies. Reapply it.
- A change to a course copy does not reach students who already generated from
  it.

That is deliberate. A student's environment should not change under them
mid-semester. If a fix is urgent, publish the specific line and ask students to
edit it and rebuild.

## What controls what

| File | Controls |
|---|---|
| `.devcontainer/devcontainer.json` | every piece of installed software, port forwarding, startup, persistence |
| `smoke-test.qmd` | the student's first-run confirmation |
| `.gitignore` | what students do not commit by accident |

There is no Dockerfile and there should not be one. Everything is a published
dev container Feature.

## Adding R packages

Edit the `packages` string in the `r-packages` Feature block. Comma separated, no
spaces.

To regenerate the list from a course's actual materials rather than guessing it:

```bash
B=<path to the course textbook or materials repo>
{ grep -rhoE '(library|require)\([A-Za-z0-9._]+\)' $B --include='*.qmd' --include='*.Rmd' \
    | sed -E 's/.*\(([A-Za-z0-9._]+)\)/\1/'
  grep -rhoE '\b[A-Za-z][A-Za-z0-9._]+::' $B --include='*.qmd' --include='*.Rmd' \
    | sed 's/:://'
  grep -rhoE 'p_load\([^)]*\)' $B --include='*.qmd' --include='*.Rmd' \
    | sed 's/p_load(//;s/)//' | tr ',' '\n' | tr -d ' "'
} | sort -u \
  | grep -vE '^(stats|tools|datasets|utils|methods|graphics|grDevices|base|parallel|compiler|grid|splines|stats4|tcltk)$'
```

Run this before each term. It over-reports slightly, since any word followed by
`::` is captured. Over-reporting is the right direction: a first version of this
list built from a narrower search missed half the packages and would have shipped
a broken environment.

## Adding Linux packages

Add to the `packages` option of the `apt-packages` Feature. Most system
dependencies are handled automatically, because `r-packages` runs with
`installSystemRequirements` on. `libmagick++-dev` is listed explicitly because
`magick` fails with a compiler error rather than a clear message.

## Updating the software

| Component | How |
|---|---|
| R | installed as latest by `r-apt`; rebuild to pick up a new release |
| Quarto | same, via `quarto-cli` |
| Claude Code | auto-updates itself inside the container |
| Node | installed by the Claude Code Feature |
| R packages | rebuild reinstalls them at current versions |

Freeze this repository once a term starts. Students who generated earlier keep
what they have, so the only thing a mid-term change affects is a student who
rebuilds.

## Storage and compute

Storage of the container itself is **free**, because there is no `image` or
`build` key and GitHub does not bill containers built from its default image.
Confirm any codespace took that path:

```bash
devcontainer-info      # look for "Definition ID: universal"
```

What students are billed for is their own files, and compute time while a
codespace runs. Checking usage inside a codespace:

```bash
df -h /
du -sh /workspaces
du -x -h -d 3 / 2>/dev/null | sort -rh | head -20
```

Measured disk usage and billable storage are **different numbers**. The first
includes the whole container; the second does not. Only the student's own billing
page shows the second.

Compute is the tighter constraint. On a 2-core machine, an hour of use consumes
two hours of the monthly figure. Tell students to stop codespaces, and mean it.

**Prebuilds are off and should stay off.** They run as GitHub Actions, consume
Actions minutes, and bill storage, all to the repository owner, which is you.
They would not speed up student codespaces anyway, because students build from
their own copies.

## Security

RStudio Server runs with `auth-none=1` in single-user mode. It has no login. The
only protection is port 8787 remaining **Private**, which is the default.

A student who sets it to Public exposes a shell. The student section says so in
plain language. Say it again in class.
