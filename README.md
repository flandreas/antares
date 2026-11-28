# Antares

> [!NOTE]
> This repository contains only the sources for the project home page and the issue tracker for the Antares application. The application's source code can be found in the [Antares source repository](https://github.com/flandreas/antares-source). 
> 
Antares is a learning platform for digital circuits. In addition to drawing and simulating digital circuits, Antares places particular emphasis on providing tools to help students better understand how these circuits work.

![Example Screen](assets/images/feature-gallery/multiview.png)

See the [project page](https://flandreas.github.io/antares/) for documentation and application installers.

If you find any bugs or are missing a feature, you are very welcome to open an issue in the issue tracker of this GitHub project.

## Building the website locally

Install Ruby 3.4 (the version series in `.ruby-version`), then run:

```sh
gem install bundler -v 2.6.9
bundle config set --local path vendor/bundle
bundle install
JEKYLL_ENV=production bundle exec jekyll build
```

Use `bundle exec jekyll serve` to preview the site at <http://localhost:4000>.
The theme and plugins are installed from `Gemfile.lock`. To update dependencies,
run `bundle update --all` and commit the updated lockfile after checking the build.

GitHub Actions builds and deploys the site when changes reach `master`. The
workflow uses Ubuntu 24.04 and reads the Ruby version from `.ruby-version`.
