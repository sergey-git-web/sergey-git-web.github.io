### Getting Started

1. You will need [Ruby](https://www.ruby-lang.org/en/) and [Bundler](https://bundler.io/) to use [Jekyll](https://jekyllrb.com/). Following [Using Jekyll with Bundler](https://jekyllrb.com/tutorials/using-jekyll-with-bundler/) to fullfill the enviromental requirement.

2. Installed dependencies in the `Gemfile`:

```sh
$ bundle install 
```

3. Run `npm start` to preview the site at [localhost:4000](http://127.0.0.1:4000/), including posts marked `published: false`.

   To see only published posts, run `bundle exec jekyll serve`. The normal `bundle exec jekyll build` also skips unpublished posts. Files under `img/` are copied in both modes.
