# dbt-docs-markdown

The dbt docs as plain Markdown, compiled from the [dbt docs source](https://github.com/dbt-labs/docs.getdbt.com) and checked for changes every two hours.

[Datamancer](https://github.com/joshuataylor/datamancer) uses it to serve dbt documentation inside JetBrains IDEs (PyCharm, DataGrip).

Hopefully you'll find it useful in your ripgrepping!

## Why this exists

The dbt docs site is a Docusaurus app, and trying to use something like ripgrep is annoying, due to it being in "source format", and not a nice compiled Markdown format.

The [docs.getdbt.com](https://docs.getdbt.com) website DOES support `.md` as a file extension (e.g. https://docs.getdbt.com/docs/introduction.md), but I wanted a way to get the final, compiled result as plaintext (markdown).

### Upstreaming patches

Most changes can be upstreamed. A few patches here are either experimental, or won't be upstreamed because the docs team has a different vision for the site.

I'd rather upstream every change/fix to [docs.getdbt.com](https://github.com/dbt-labs/docs.getdbt.com), especially as the docs folks over at dbt Labs have been a pleasure to work with, and receptive to proposed changes.

Until August 2026, the compiled docs needed a bunch of fixes, which I kept in a branch. These are now upstream ([all my PRs](https://github.com/dbt-labs/docs.getdbt.com/pulls?q=is%3Apr+author%3Ajoshuataylor+sort%3Aupdated-desc)):

- [Hide rendered UI-only elements (glyphs, pills, icons) from Markdown - #9980](https://github.com/dbt-labs/docs.getdbt.com/pull/9980)
- [Strip data-md-hide elements from generated Markdown - #9868](https://github.com/dbt-labs/docs.getdbt.com/pull/9868)
- [Fix `<Constant>` inside code fences and inline code - #9832](https://github.com/dbt-labs/docs.getdbt.com/pull/9832)
- [Strip React SSR comment markers from generated llms-txt markdown - #9772](https://github.com/dbt-labs/docs.getdbt.com/pull/9772)
- [Remove duplicated entries in dbt-versions - #9783](https://github.com/dbt-labs/docs.getdbt.com/pull/9783)
- [Fix broken tables in generated markdown (Loading table/Search table..) - #9769](https://github.com/dbt-labs/docs.getdbt.com/pull/9769)
- [Give each tab panel a labelled heading in generated markdown - #9773](https://github.com/dbt-labs/docs.getdbt.com/pull/9773)
- [Fix mistyped Constant, Term, and Lifecycle names in docs - #9776](https://github.com/dbt-labs/docs.getdbt.com/pull/9776)
- [Close the unterminated code fence in the alias snapshot example - #9771](https://github.com/dbt-labs/docs.getdbt.com/pull/9771)
- [Generate compiled per-page markdown from rendered HTML - #9765](https://github.com/dbt-labs/docs.getdbt.com/pull/9765)
- [Only show supported dbt Core features in the sidebar - #9745](https://github.com/dbt-labs/docs.getdbt.com/pull/9745)
- [Create rehype plugin that readds markdown codeblock language to codeblocks - #8684](https://github.com/dbt-labs/docs.getdbt.com/pull/8684)

## GitHub Action

The workflow only rebuilds when the docs source, my patches or the release data have changed, plus once a day regardless. It writes a set of `.md` files for each supported dbt version:

```text
docs/
  blog/     # the dbt Developer Blog, YYYY-MM-DD-<slug>.md
  v1/
    1_11/
    1_12/
    1_13/
  v2/
    2_0/
    2_1/
```

Each version directory also has an `llms.txt` page index. The `llms-full.txt` (which is every page in one file) is left out, because it is over 11 MB per version.

The blog is the same for every version, so it's only built once. I only keep the posts, not the list, tag or author pages. The date is at the start of the file name so the posts sort in order. Links between posts work locally, and links to the rest of the site go to docs.getdbt.com.

Every file is a fully compiled page with partials inlined, components expanded and carrying only the content that applies to that version and product. :tada:

The list of builds comes from `dbt-versions.js` in the source repo, so new versions and products are picked up on their own. (Hopefully!)

### Patches

These are still in my [`feature/fix-markdown`](https://github.com/joshuataylor/docs.getdbt.com/tree/feature/fix-markdown) branch, which gets applied to the docs source before each build:

- Keep every card on index pages. Without this, a page like [list-of-commands](https://docs.getdbt.com/category/list-of-commands.md) only has its first card.
- Turn embedded videos (Loom, Wistia) into links, because they'd otherwise disappear.
- Nest tab headings under the section they're in, instead of always using `###`.
- Convert `<br>` to line breaks, except in tables.
- Remove links that go nowhere (the guide "Menu" toggle, the version switcher, image lightboxes), and icon links that repeat the text link beside them.
- Strip zero-width spaces from headings.
- Add a description to the `allow_jinja_file_extensions` page, so its card doesn't show a stray table row.
- Allow broken links in the build, because each version leaves out pages that other pages link to.
