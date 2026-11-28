source "https://rubygems.org"
ruby "~> 3.4.0"

gem "minimal-mistakes-jekyll", "~> 4.28"

# Keep Jekyll and its plugins compatible with the GitHub Pages bundle.
gem "github-pages", "~> 233", group: :jekyll_plugins

gem "rake"

# Explicit standard-library dependencies for Jekyll and its plugins on modern Ruby.
gem "base64"
gem "bigdecimal"
gem "csv"
gem "logger"

# If you have any plugins, put them here!
group :jekyll_plugins do
  gem "jekyll-feed"
  gem "jekyll-sitemap"
  gem "jekyll-paginate"
  gem "jekyll-seo-tag"
  gem "jekyll-compose"
  gem "jekyll-redirect-from"
  gem 'jekyll-asciidoc', "~> 3.0.0"
  gem 'jemoji'
  gem "jekyll-analytics", "~> 0.1", git: 'https://github.com/hendrikschneider/jekyll-analytics', ref: '40e09570dea80e3a9ecb0ad796aad1c434ff067c'
end

# Windows and JRuby do not include zoneinfo files.
install_if -> { RUBY_PLATFORM =~ %r!mingw|mswin|java! } do
  gem "tzinfo-data"
end

# Performance-booster for watching directories on Windows
gem "wdm", "~> 0.2.0", :install_if => Gem.win_platform?

gem "webrick", "~> 1.7"
