source "https://rubygems.org"

gem "jekyll", "~> 4.4"
# Liquid 4 needs an explicit bigdecimal dependency with Ruby 3.4.
gem "bigdecimal", "~> 4.1"

group :jekyll_plugins do
  # Loads chulapa2 from GitHub, as set by remote_theme in _config.yml.
  gem "jekyll-remote-theme"
  # Page numbers for the posts on the home page.
  gem "jekyll-paginate"
  # sitemap.xml, which the 404 page reads to suggest the closest page.
  gem "jekyll-sitemap"
  # Fills in your name, avatar and site address from your GitHub repository.
  gem "jekyll-github-metadata"
end

# Retries GitHub requests from jekyll-github-metadata.
gem "faraday-retry"

# Only for previews on Windows.
gem "tzinfo-data", platforms: [:windows]
gem "wdm", ">= 0.1.0", platforms: [:windows]
