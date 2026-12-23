# <span class="chulapa">chulapa2</span> 101

A ready-to-use personal blog built with [<span class="chulapa">chulapa2</span>](https://github.com/dieghernan/chulapa2),
a Jekyll theme on Bootstrap 6. It comes with nine sample posts, an About
page, archives, search, feeds and a page of component examples, ready for
you to make your own.

[See the live site](https://dieghernan.github.io/chulapa2-101/).

You do everything on github.com, in about 10 minutes. You need a free
[GitHub account](https://github.com/signup) and no software on your
computer.

## 1. Create your repository

Select [Use this template > Create a new repository](https://github.com/dieghernan/chulapa2-101/generate).
Give it a name, such as `my-site`, set it to **Public**, and select
**Create repository**.

**Result:** a repository with the same files as this one. Your site will be
public, so leave out anything you would not share.

## 2. Turn on GitHub Pages

In your repository, open **Settings > Pages**. Under **Build and
deployment**, set **Source** to **GitHub Actions**.

**Result:** the Source menu shows GitHub Actions. The site publishes after
your next commit, in step 3.

## 3. Make it yours

Open `_config.yml` and select the pencil icon to edit it. Under
**1. Getting started**, change these lines and keep the spaces before each
value:

```yaml
title               :     Ana in Madrid
description         :     Notes and stories from Madrid
```

```yaml
author:
  name              :     Ana García
```

Select **Commit changes** and confirm. Then open the **Actions** tab: the
**Deploy site to Pages** workflow builds your site in one or two minutes.

**Result:** **Settings > Pages** shows your site's address, such as
`https://ana.github.io/my-site/`. Your title is in the navbar and your name
in the footer. Every commit to `main` publishes the site again.

The home page heading and subtitle come from `title` and `description` in
`_config.yml`. To give the home page its own heading and subtitle, add
`title` and `subtitle` between the `---` lines at the top of `index.html`.

## 4. Write your first post

In the `_posts` folder, select **Add file > Create new file**. Name it with
today's date and a short title, such as `2026-12-07-hello.md`, and paste:

```markdown
---
title: Hello
categories: [Journal]
tags: [journal]
---

This is my first post. Text can be **bold**, *italic* or a
[link](https://github.com/).
```

Commit the file.

**Result:** after the next build, the post is the first card on the home
page. A post dated in the future stays hidden until a build runs on or after
that date.

To add an image, upload it to a folder such as `assets/img/` with
**Add file > Upload files**, and add this line to the post, with a
description of the image:

```markdown
![The Retiro pond at sunset]({{ '/assets/img/retiro.jpg' | relative_url }})
```

## 5. Change the look

In `_config.yml`, change `skin: media` under `chulapa-skin` to another
skin from the [skin catalog](https://dieghernan.github.io/chulapa2/skins),
such as `flatly` or `journal`.

**Result:** the new colors and fonts, with a dark mode from the selector in
the navbar. To generate the colors from your own instead, set `skin: auto`
and a color in `primary-base`. The
[theming guide](https://dieghernan.github.io/chulapa2/docs/theming) explains
every option.

## 6. Replace the sample content

| File | What to do |
| --- | --- |
| `_posts/` | Delete the nine sample posts when you have your own. |
| `_pages/about.md` | Write about yourself and change the `hello@example.com` address. |
| `index.html` | Change the introduction. Add `title` and `subtitle` at the top if you want to override the defaults from `_config.yml`. |
| `_pages/sink.md` | Keep it as a source of examples, or delete it and its **Components** entry under `navbar.nav` in `_config.yml`. |

Keep the other files in `_pages/`: they make the archive, category, tag,
search and 404 pages.

### Before you share your site

- [ ] `title`, `description` and `author.name` in `_config.yml` are yours.
- [ ] The home page heading and subtitle are yours, and you have replaced the introduction in `index.html`.
- [ ] The About page has your text and contact address.
- [ ] The sample posts are gone or replaced.
- [ ] The menu in `_config.yml` lists only pages you keep.

## 7. Go further

- **Components:** the Components page shows callouts, tables, code,
  footnotes, equations, diagrams, galleries, video and a map. Copy them
  from [its source](_pages/sink.md).
- **More settings:** parts 2 and 3 of `_config.yml` hold the menu, footer,
  search, comments, analytics, fonts and every other option. The
  [configuration reference](https://dieghernan.github.io/chulapa2/docs/configuration)
  describes each one.
- **Your own HTML and CSS:** the files in `_includes/custom/` and
  `assets/css/custom.scss` contain only comments until you add your code.
  See [Add your own CSS and HTML](https://dieghernan.github.io/chulapa2/docs/custom-css-and-html).
- **Custom domain:** set `url` in `_config.yml`, such as
  `https://example.com`. On GitHub Pages without one, leave `url` and
  `baseurl` blank: the workflow sets them.
- **Preview on your computer:** install [Ruby](https://www.ruby-lang.org/),
  then run `bundle install` and `bundle exec jekyll serve` in the repository
  folder and open <http://localhost:4000>.
- **Stay on one theme version:** `remote_theme: dieghernan/chulapa2` loads
  the latest version at every build. Append `@` and a release tag or commit,
  such as `dieghernan/chulapa2@v0.1.0-alpha.1`, to pin it.
- **Coming from <span class="chulapa">chulapa</span>?** Read the
  [migration guide](https://dieghernan.github.io/chulapa2/docs/migrating-from-chulapa).

## If the build fails

Open **Actions**, select the failed run and read the failed step:

- **Run `actions/configure-pages`** fails when Pages does not use GitHub Actions. Repeat
  [step 2](#2-turn-on-github-pages), then select **Re-run all jobs**.
- **Run `bundle exec jekyll build`** reports a YAML error when the
  indentation in `_config.yml` or in a post's front matter is off. Compare
  it with the examples above, commit the fix and wait for the new run.
- **`cannot load such file -- bigdecimal`** can affect older copies of the
  template. Add `gem "bigdecimal"` to `Gemfile` after the `jekyll`
  line, then commit the fix. See [issue #207](https://github.com/dieghernan/chulapa2/issues/207).

To publish without a new commit, open **Actions > Deploy site to Pages** and
select **Run workflow**.

## License

[MIT](LICENSE). Sample images from [Lorem Picsum](https://picsum.photos/),
served from Unsplash.
