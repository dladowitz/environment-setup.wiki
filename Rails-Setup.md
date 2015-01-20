## Rspec
1. Install Rspec using documentation: https://github.com/rspec/rspec-rails
2. remove `--warnings` from **.rspec** file

## Factory Girl
1. Install using documentation: https://github.com/thoughtbot/factory_girl_rails
2. Add to rails_helper.rb:

`#Include Factory Girl syntax to simplify syntax from: FactoryGirl.create(:category, name: "Comedy")) to: create(:category, name: "Comedy"))`
`config.include FactoryGirl::Syntax::Methods`


## Cucumber & Capybara
1. Install Cucumber using documentation from: https://github.com/cucumber/cucumber-rails
2. Install Capybara using documentation from: https://github.com/jnicklas/capybara
3. Add `require 'capybara/rails'` to rails_helper.rb not spec_helper.rb


## Annotate

1. Add `gem 'annotate'` to gem file.
2. Set up config file with: `rails g annotate:install`
3. set config file to not annotate tests, fixtures and factories(auto_annotate_models.rake).

* 'exclude_tests'        => "true",
* 'exclude_fixtures'     => "true",
* 'exclude_factories'    => "true",

## CanCan
1. Add to gem file gem `'cancancan', '~> 1.9'`
2. Add ability file with `rails g cancan:ability`
https://github.com/CanCanCommunity/cancancan

## Default Gemset

* source 'https://rubygems.org'
* ruby '2.1.2'
* gem 'rails', '4.1.6'

* gem 'bcrypt'
* gem 'cancancan', '~> 1.9'

group :development do
*   gem 'annotate'
*   gem 'awesome_print'
*   gem 'better_errors'
*   gem 'spring'