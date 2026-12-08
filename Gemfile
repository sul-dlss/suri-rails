# frozen_string_literal: true

source 'https://rubygems.org'
git_source(:github) { |repo| "https://github.com/#{repo}.git" }

gem 'bootsnap' # Added in Rails 5.2 to speed up boot times
gem 'committee'
gem 'honeybadger'
gem 'okcomputer'
# Temporary pin until the sul-suri-prod upgrade is complete. See https://github.com/sul-dlss/operations-tasks/issues/4637
# Once the server upgrade is complete, remove the pin, bundle install and test deploys to all servers.
gem 'pg', '<= 1.7.0' # pinned on Dec 8, 2026.
gem 'puma' # Use Puma as the app server
gem 'rails', '~> 8.1.0'

group :development, :test do
  # Security audit for known security defects in code (use config/brakeman.ignore to ignore issues)
  gem 'brakeman', require: false
  # Call 'byebug' anywhere in the code to stop execution and get a debugger console
  gem 'byebug'
  gem 'rspec'
  gem 'rspec_junit_formatter'
  gem 'rspec-rails'
  gem 'rubocop'
  gem 'rubocop-capybara'
  gem 'rubocop-factory_bot'
  gem 'rubocop-performance'
  gem 'rubocop-rails'
  gem 'rubocop-rspec'
  gem 'rubocop-rspec_rails'
  gem 'simplecov'
end

group :deployment do
  gem 'capistrano-passenger', require: false
  gem 'capistrano-rails', require: false
  gem 'dlss-capistrano', require: false
end
