# R, Quarto and Claude Code, in a browser

A GitHub Codespaces environment that gives you a full Linux machine running R,
Quarto, Git and Claude Code, reached entirely through a browser. You install
nothing on your own computer.

It exists for students whose own machine cannot run the software: a Chromebook, a
tablet, a locked-down work laptop, or a computer that IT will not let you install
on.

> **This is the generic base repository.**
>
> If you are a student, use the link your instructor gave you for your course,
> which points at a copy of this repository set up for that course's packages.
>
> If you are an instructor, see [For instructors](#for-instructors) at the bottom.

---

# For students

## What you get

A Linux computer in the cloud, running:

| | |
|---|---|
| **R** | the statistical language your analysis runs in |
| **VS Code** | the editor, which opens automatically |
| **Quarto** | for rendering documents |
| **Git** | already signed in to your GitHub account |
| **Claude Code** | the AI coding agent, in the terminal |

You work in one window. VS Code is the editor, and Claude Code runs in the
terminal at the bottom of it. Both see the same files.

**This environment does not include RStudio.** If your course material shows
RStudio, the R code is identical; only the buttons differ.

## Before you start

1. **A GitHub account.** Free is enough. If you are a student at an accredited
   school, also apply for [GitHub Education](https://github.com/settings/education/benefits),
   which raises your monthly allowance.
2. **A Claude subscription of your own.** Claude Code requires a paid plan. Your
   syllabus has the details and the cost.
3. **A browser.** That is the entire list of software you install.

## Getting started

### 1. Make your own copy

At the top of this repository, click **Use this template**, then
**Create a new repository**. In the **Owner** dropdown choose **your own
account**, name it, and create it.

> Do not use "Open in a codespace" from that menu. It skips creating a
> repository, and you would have nowhere to save your work.

### 2. Turn off tracker and ad blockers for this site

**Do this first. It is the single most common way this fails, and the error
message tells you nothing.**

Browser extensions that block trackers or ads will block
`tunnels.api.visualstudio.com`, which is the service the codespace uses to reach
your machine. When that happens the page loads, appears to connect, and then
shows **"Oh no, it looks like you are offline!"** with `Error: Network Error`.
Your internet is fine. An extension cancelled the request.

Confirmed on 2026-08-29: **Norton Anti-Tracker** does this. Any similar extension
can.

The fix is to disable the extension for this site, or allowlist
`tunnels.api.visualstudio.com` in its settings. You do not have to uninstall
anything.

If you want to confirm an extension is the cause, open the browser console with
`Ctrl/Cmd + Option + J` and look for `ERR_BLOCKED_BY_CLIENT`. Chrome prints that
code only when an extension blocks a request.

### 3. Start the environment

In your new repository: green **Code** button, **Codespaces** tab,
**Create codespace on main**.

**The first build takes between half an hour and three quarters of an hour.**
That is measured, not a guess. The machine is compiling about forty R packages
and there is no useful progress bar. It is not stuck.

Start it well before you need it. You only pay this once. Opening it again later
takes seconds.

### 4. Sign in to Claude Code

In the terminal at the bottom of the VS Code window:

```bash
claude
```

Choose **Claude account with subscription**.

This flow is **verified working** in a Codespace, on 2026-08-29. Read the steps
before you start, because one of them looks broken when it is working:

1. Press **`c`** to copy the sign-in link.
2. Open it in a new browser tab and sign in.
3. **Your browser will show a code instead of sending you back.** That is normal
   here. Claude cannot reach back into the container, so it hands you a code
   instead.
4. Copy that code, return to the terminal, and paste it at the prompt.
5. **Nothing will appear on screen when you paste.** The field is hidden, like a
   password box. It looks like the paste did not work. It did.
6. Press **Enter**.

If you get an error, the most likely cause is that nothing was actually pasted,
because an empty entry gives the same error as a wrong code. Copy the code again
and retry. If `Ctrl+V` does nothing, try `Ctrl+Shift+V`.

To confirm it worked, ask Claude an actual question. Do not rely on
`claude auth status`, which can report the wrong thing inside a container.

### 5. Check that everything works

Open `smoke-test.qmd` and click **Preview** in the toolbar, or press
`Ctrl/Cmd + Shift + K`.

A document should appear with a plot in it. That confirms R, Quarto and the
graphics stack are all working. Delete the file afterwards.

To check by hand instead, in the terminal:

```bash
R --version
quarto --version
claude --version
```

### 6. Where your files live

Everything is in `/workspaces/` followed by your repository name. That is what
VS Code has open, and the same folder Claude Code reads and writes.

Ask Claude to change a file and it changes in the editor. There is one copy of
everything.

### 7. Installing a package the course did not include

In the R terminal, or in a code chunk:

```r
install.packages("somepackage")
pacman::p_load(somepackage)
```

Packages you install are kept. They survive stopping and restarting, and they
survive a container rebuild.

### 8. Saving your work

Nothing reaches GitHub until you commit and push.

In VS Code's **Source Control** panel on the left: type a message, click
**Commit**, then **Sync Changes**. Or in the terminal:

```bash
git add .
git commit -m "what I did"
git push
```

Git is already signed in as you. There is nothing to configure.

Get into the habit of pushing at the end of every session.

### 9. Stop the codespace when you finish

**You are charged for time it is running**, out of a monthly allowance, whether
or not you are typing.

Go to [github.com/codespaces](https://github.com/codespaces), find yours, and
choose **Stop codespace**. It also stops itself after 30 minutes of inactivity,
but that is 30 minutes of your allowance.

### 10. Coming back

Return to [github.com/codespaces](https://github.com/codespaces) and open the
same one. Your files, your installed packages and your Claude sign-in are all
still there.

Create a **new** codespace only if you want to start clean. Each one you keep
uses storage.

### 11. If you delete the codespace

Gone: anything you did not push, any package you installed, and your Claude
sign-in.

Kept: everything you pushed to GitHub.

That is the argument for pushing often.

## Troubleshooting

**"Oh no, it looks like you are offline" or `Error: Network Error`.** Almost
always a tracker or ad blocker extension. See step 2. Norton Anti-Tracker is
confirmed to cause it.

**The build failed, or nothing works.** Open the build log the error links to and
read the last twenty lines. A failed build can still present as a working
codespace with nothing installed in it, so if R is missing entirely, that is
what happened. Send your instructor the log.

**`smoke-test.qmd` will not render.** Send your instructor the error and the
output of the first chunk in that file.

**`claude: command not found`.** Open a fresh terminal. If it persists, rebuild
the container: `Ctrl/Cmd + Shift + P`, then **Codespaces: Rebuild Container**.

**Claude will not accept the login code.** See step 3. Almost always an empty
paste rather than a wrong code.

**"You have used all of your included usage."** You have hit the monthly
allowance. Wait for it to reset, or export your work to a branch so nothing is
lost. Tell your instructor either way, because there are other options.

---

# For instructors

## The three tiers

This repository is the **generic base**. Students should not use it directly.

```
  rstudio-claude-codespace        this repo, template enabled
            |
     Use this template            you, once per course
            |
  <course>-codespace              course copy, template enabled
            |
        students                  one repository each
```

Only three things differ between base and course copy: the **R package list** in
`devcontainer.json`, the **smoke test**, and the **course name** in this README.

## Setting up a course

1. From this repository, **Use this template** to create `<course>-codespace`
   under your own account.
2. Edit the `packages` list in `.devcontainer/devcontainer.json`.
3. Adjust `smoke-test.qmd` if you want it to show something recognisable.
4. Replace the banner at the top of this README.
5. **Settings > General > tick "Template repository".** A repository created from
   a template is not itself a template until you do this. It can also be set with
   `gh api -X PATCH repos/OWNER/REPO -F is_template=true`.
6. Create one throwaway repository from the course copy, build a codespace, and
   confirm it works before handing out the link.

Do not skip step 6. The package list is what changed, and the package list is
what fails.

## Why there is no RStudio

Removed 2026-08-29 after five builds. RStudio Server was the source of every
failure: the Feature does not start `rserver` and its own published startup
example (`postAttachCommand`) does not work in Codespaces; port 8787 forwarding
produced a malformed preview tile; single-user mode runs `auth-none=1`, so a
student who set the port to Public would publish a shell; the RStudio Git pane
cannot see the Codespaces GitHub credentials without patching `~/.Renviron`; and
Codespaces does not count RStudio traffic as activity, so sessions idle out
mid-class.

VS Code has none of those problems, and Claude Code runs in its terminal, which
is where the work actually happens.

## Updating

Repositories created from a template have **unrelated histories**. Nothing
propagates: a change here does not reach your course copies, and a change to a
course copy does not reach students who already generated from it. That is
deliberate. A student's environment should not change under them mid-semester.

## What controls what

| File | Controls |
|---|---|
| `.devcontainer/devcontainer.json` | all installed software, extensions, persistence |
| `smoke-test.qmd` | the student's first-run confirmation |
| `.gitignore` | what students do not commit by accident |

No Dockerfile, and there should not be one. Everything is a published dev
container Feature.

## Adding R packages

Edit the `packages` string in the `r-packages` Feature. Comma separated, no
spaces.

To regenerate the list from a course's actual materials rather than guessing:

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

Run it before each term. It over-reports slightly, which is the right direction:
an earlier, narrower search missed half the packages and shipped a broken
environment.

**Two packages must stay out.** `MASS` ships with R and makes pak fail with
`dependency conflict`. `FeatureHashing` was archived on CRAN on 2025-01-19 and
cannot be installed anywhere.

**`languageserver` must stay in.** The `REditorSupport.r` extension requires it.

## Adding Linux packages

Add to the `packages` option of the `apt-packages` Feature. Most system
dependencies are handled automatically because `r-packages` runs with
`installSystemRequirements`. `gfortran`, `libblas-dev` and `liblapack-dev` are
listed explicitly because the default image has no Fortran toolchain, and R
packages carrying Fortran fail to link without them.

## Build time

**30 to 45 minutes**, measured across three successful builds of identical
configuration. Every package compiles from source.

The container itself takes 85 seconds. All of the rest is R packages.

Two ways to fix this, neither yet done:

- **Codespaces prebuilds.** Creation drops to about two minutes. Costs you
  Actions minutes and prebuild storage.
- **r2u binaries.** The `r-apt` Feature already configures r2u as an apt source
  and we bypass it, because `pak` installs from CRAN source. Setting
  `installBspm: true` would likely make installs binary and cut the build to
  minutes. Untested.

## Storage and compute

Container storage is **free**, because there is no `image` or `build` key and
GitHub does not bill containers built from its default image. Confirm with:

```bash
devcontainer-info      # look for "Definition ID: universal"
```

Measured on a real build: 18 GB on disk, 2.5 MB billable. Students are billed for
their own files and for compute while a codespace runs.

Compute is the tighter constraint. On a 2-core machine an hour of use consumes
two hours of the monthly figure. Tell students to stop codespaces.

**Prebuilds are off.** They run as GitHub Actions, consume Actions minutes, and
bill storage, all to the repository owner.
