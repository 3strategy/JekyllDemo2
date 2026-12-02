# מעבדת המגדלור

A Hebrew Jekyll demo with two fictional Python lessons and the Minimal Mistakes remote theme.

## Local preview

Use Ruby 3.2.3 and Bundler 2.7.2. On Ubuntu, building the gems requires a compiler, Ruby headers, and OpenSSL headers (`build-essential`, `ruby-dev`, and `libssl-dev`). From the repository root, run the following commands.

```sh
bundle install
bundle exec jekyll serve --port 4001
```

Open <http://localhost:4001/JekyllDemo2/>. If Ubuntu exposes Bundler as `bundle3.2`, use that command in place of `bundle`.

## Editing

Edit `index.md` for the homepage, `lessons/` for lesson content, and `_data/navigation.yml` for the menu. Use Jekyll's `relative_url` filter for links in Markdown and site-relative paths in the menu. Set `lang="en" dir="ltr"` on standalone English passages and `dir="ltr"` on visible URLs.

Pushes to `main` trigger the GitHub Pages workflow, which uses the latest Ruby 3.2 patch available on the runner. The published site is <https://3strategy.github.io/JekyllDemo2/>.
