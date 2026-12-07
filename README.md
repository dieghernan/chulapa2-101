# <span class="chulapa">chulapa2</span> 101

A ready-to-use personal blog built with [<span class="chulapa">chulapa2</span>](https://github.com/dieghernan/chulapa2),
a Jekyll theme on Bootstrap 6. It includes three sample posts, a paginated
home page, an About page, archives by year, category and tag, MiniSearch
search, subscription feeds and a page with every component, ready to copy.
It uses the Media skin, with a dark mode generated from it.

[See the live site](https://dieghernan.github.io/chulapa2-101/).

## Create and publish your site

You can do everything on GitHub. You need no software on your computer.

1. Select [Use this template](https://github.com/dieghernan/chulapa2-101/generate)
   and create your repository. Make it public.
2. In your new repository, open **Settings > Pages** and set **Source** to
   **GitHub Actions**.
3. Open `_config.yml`, select the pencil icon and change `title`,
   `description` and `author.name`. Commit the changes to `main`.

The workflow also ran when you created the repository and failed, because
Pages was still off. Your commit in step 3 starts it again.

The **Actions** tab shows the build. When it finishes, **Settings > Pages**
shows your site's address, such as `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`.
Every commit to `main` publishes the site again.

The workflow sets the site's address and path for you, and fills in your
avatar from your GitHub profile. To use a custom domain, set `url` in
`_config.yml`.

## Add your content

| What to change | File or folder |
| --- | --- |
| Site title, description, your name and the menu | `_config.yml` |
| Home page introduction | `index.html` |
| About page | `_pages/about.md` |
| Blog posts | `_posts/` |
| Archive, category and tag pages | `_pages/archive.md`, `_pages/categories.md` and `_pages/tags.md` |
| Component examples | `_pages/sink.md` |

To add a post, create a file in `_posts/` whose name starts with its date,
such as `_posts/2026-06-01-hello.md`, and start it with:

```markdown
---
title: Hello
categories: [Journal]
tags: [journal]
---

This is my second post.
```

A post with a future date stays unpublished until a build runs on or after
that date. Edit or delete the sample posts and replace the sample text and
the `hello@example.com` address on About before you publish your own content.

The sample images come from [Lorem Picsum](https://picsum.photos/). To use your
own, upload them to a folder such as `assets/img/` and link them with
`relative_url`:

```markdown
![A description of the image]({{ '/assets/img/my-photo.jpg' | relative_url }})
```

Write alternative text that describes each image.

## Explore the components

**Components**, in the menu, shows callouts, tables, code, footnotes,
equations, diagrams, galleries, a carousel, video and a map. Open
[its source](_pages/sink.md) to copy an example into your own pages.

About and Components form the **Starter tour**, a reading series. Its name
is under `series` in `_config.yml`, and each page joins it in its front
matter. To remove the components page, delete `_pages/sink.md` and its entry
under `navbar.nav` in `_config.yml`.

## Change the look

Change `skin: media` under `chulapa-skin` to any skin in the
[skin catalog](https://dieghernan.github.io/chulapa2/skins).
`use-dual-mode: true` adds a dark mode: the skin's own dark version when it
has one, or one generated from it. To choose the dark skin yourself,
uncomment `chulapa-skin-dark` and set its `skin`. To generate a
palette from your own color instead, set `skin: auto` and `primary-base`
under `vars`. The [theming guide](https://dieghernan.github.io/chulapa2/docs/theming)
lists every option.

`_config.yml` lists every setting of <span class="chulapa">chulapa2</span>.
Blank settings use the theme defaults, and commented lines show optional
features, such as comments, analytics, Google Fonts and Font Awesome. The
[configuration reference](https://dieghernan.github.io/chulapa2/docs/configuration)
describes each one.

## Customization files

These files contain only comments, so they change nothing until you add
your own code:

| File | Adds |
| --- | --- |
| `_includes/custom/custom_head_before_css.html` | HTML in `<head>`, before the theme stylesheets. |
| `_includes/custom/custom_head.html` | HTML at the end of `<head>`, such as favicons. |
| `_includes/custom/custom_bottomscripts.html` | Scripts at the end of each page. |
| `_includes/custom/custom_article_footer.html` | HTML after the content of each post and page. |
| `_includes/custom/giscus.html` | Your [Giscus](https://giscus.app/) comments script. |
| `assets/css/custom.scss` | Your CSS or Sass, loaded after the theme stylesheet. |

Keep the two `---` lines at the top of `custom.scss`. The
[custom CSS and HTML guide](https://dieghernan.github.io/chulapa2/docs/custom-css-and-html)
has examples.

## Preview on your computer

This is optional. Install [Ruby](https://www.ruby-lang.org/) and Bundler,
then run from the repository folder:

```sh
bundle install
bundle exec jekyll serve
```

Open <http://localhost:4000>. Restart Jekyll after changing `_config.yml`.

## Update the theme

`remote_theme: dieghernan/chulapa2` loads the latest version of the theme at
every build. To stay on one version, append `@` and a release tag or commit,
such as `dieghernan/chulapa2@904b074`, and change it when you want to update.

Coming from a <span class="chulapa">chulapa</span> site? Read the
[migration guide](https://dieghernan.github.io/chulapa2/docs/migrating-from-chulapa).

## License

[MIT](LICENSE). Sample images from [Lorem Picsum](https://picsum.photos/),
served from Unsplash.
