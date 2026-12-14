# Git Workshop: Build and Publish Your Portfolio

A hands-on Git and GitHub workshop run with GDG (about 2 hours). By the end you will have a **personal portfolio website live on GitHub Pages**, and you will have used Git with a partner the way real teams do: branches, pull requests, reviews and merges.

## What's in this repo

| File | What it is |
|---|---|
| [`Git_workshop_GDG.pptx`](Git_workshop_GDG.pptx) | The workshop slides |
| [`1. Intro and recap get ready for the Git workshop.docx`](1.%20Intro%20and%20recap%20get%20ready%20for%20the%20Git%20workshop.docx) | **Start here.** Install Git, set it up, sign in to GitHub (token), quick command recap |
| [`2. Path A Portfolio from a GitHub template.docx`](2.%20Path%20A%20Portfolio%20from%20a%20GitHub%20template.docx) | Step-by-step guide for Path A |
| [`2. Path B Design your own portfolio with Google Stitch.docx`](2.%20Path%20B%20Design%20your%20own%20portfolio%20with%20Google%20Stitch.docx) | Step-by-step guide for Path B |
| [`DESIGN.md`](DESIGN.md) | Example design file for Path B. Use it as inspiration, then write your own |
| [`3. Bonus Your GitHub profile README.docx`](3.%20Bonus%20Your%20GitHub%20profile%20README.docx) | Bonus: make your GitHub profile page stand out |

## Before the workshop

Bring a laptop with:

- [ ] Git installed (`git --version` works in a terminal)
- [ ] VS Code installed
- [ ] A GitHub account you can sign in to
- [ ] Git name and email set (see the Intro guide)

The **Intro and recap** guide walks you through each of these.

## Part 1: Your portfolio

Pick one path:

- **Path A: start from a GitHub template.** Fork a ready-made portfolio template (e.g. Academic Pages), fill in your own content and publish it.
- **Path B: design your own.** Write a `DESIGN.md` that describes who you are, generate a multi-page site with Google Stitch, bring the code into your repo and publish it.

Both paths end the same way:

```bash
git add .
git status        # check what you're about to commit
git commit -m "Personalise my portfolio"
git push
```

Then turn on **GitHub Pages** in your repo settings. From then on, every push to `main` updates your website.

Tip: if you name your repo `<your-username>.github.io`, your site lives at `https://<your-username>.github.io`. Any other name puts it at `https://<your-username>.github.io/<repo-name>/`.

## Part 2: Work with a partner

1. Add your partner as a **collaborator** on your portfolio repo.
2. Your partner clones your repo and creates a **branch**.
3. They update one of your project pages, commit and push the branch.
4. They open a **pull request**. You review it and merge it.
5. You run `git pull` to bring the change to your computer.

Then swap roles.

## Bonus

- Resolve a merge conflict on purpose.
- Create your **GitHub profile README**: a repo named exactly like your username.
- Collect GitHub achievement badges along the way.

## Useful commands

| Command | What it does |
|---|---|
| `git clone <url>` | Download a repo to your computer |
| `git status` | Show what changed |
| `git add .` | Stage all changes |
| `git commit -m "message"` | Save a version |
| `git push` | Send your commits to GitHub |
| `git pull` | Get the latest commits from GitHub |
| `git switch -c <branch>` | Create and switch to a new branch |
| `git switch main` | Go back to `main` |

## Stuck?

- **Push asks for a password:** GitHub needs a token or browser sign-in, not your account password. See *Sign in* in the Intro guide.
- **Can't push to your partner's repo:** fine-grained tokens only work on repos you own. Use browser sign-in (Git Credential Manager) or a classic token with the `repo` scope.
- **Site looks unstyled at `/<repo-name>/`:** set `baseurl` (Jekyll templates) or use relative links.
- **Pages deploy failed or timed out:** open the **Actions** tab and re-run the failed job.

---

Prepared by Karolina Trajkovska, teaching assistant for Computer Practicum 1 at UP FAMNIT.
