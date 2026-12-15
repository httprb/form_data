# frozen_string_literal: true

source "https://rubygems.org"

gem "rake"

group :development do
  # Duel requires Ruby 3.3 or later
  gem "duel", ">= 0.4.0" if Gem::Version.new(RUBY_VERSION) >= Gem::Version.new("3.3")
  gem "stackprof", platforms: :mri
end

group :test do
  gem "minitest", "~> 6.0"

  gem "rubocop"
  gem "rubocop-minitest"
  gem "rubocop-performance"
  gem "rubocop-rake"

  gem "simplecov", ">= 1", require: false

  gem "mutant-minitest"

  gem "yardstick"
end

group :sig do
  # Steep 2.2 requires Ruby 3.3 or later
  gem "steep", ">= 2.2" if Gem::Version.new(RUBY_VERSION) >= Gem::Version.new("3.3")
end

group :doc do
  gem "kramdown"
  gem "yard"
end

# Specify your gem's dependencies in form_data.gemspec
gemspec
