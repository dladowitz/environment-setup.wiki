## Rspec
1. Install Rspec using documentation: https://github.com/rspec/rspec-rails
2. remove `--warnings` from **.rspec** file

## Factory Girl
1. Install using documentation: https://github.com/thoughtbot/factory_girl_rails
2. Add to rails_helper.rb:

`#Include Factory Girl syntax to simplify syntax from: FactoryGirl.create(:category, name: "Comedy")) to: create(:category, name: "Comedy"))`
`config.include FactoryGirl::Syntax::Methods`

## Annotate

1. Add `gem 'annotate'` to gem file.
2. Set up config file with: `rails g annotate:install`
3. set config file to not annotate tests, fixtures and factories.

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
* gem 'bootstrap-sass', '~> 3.2.0' #bootstrap isn't really being used. Imported through a Ace theme folder for main site.
gem 'bootstrap3-datetimepicker-rails', '~> 3.1.3'
gem 'breadcrumbs_on_rails'
gem 'cancancan', '~> 1.9'
gem 'coffee-rails', '~> 4.0.0'
gem 'draper', '~> 1.3'
gem 'font-awesome-rails'
gem 'haml-rails'
gem 'jbuilder', '~> 2.0'
gem 'jquery-rails'
gem 'momentjs-rails', '>= 2.8.1'
gem 'sass-rails', '~> 4.0.3'
gem 'thin'
# gem 'validates_timeliness', '~> 3.0' #TODO Move back to official version on Rails 4.2. Currently throwing deprecation warnings in rspec.
gem 'validates_timeliness', github: 'razum2um/validates_timeliness', ref: 'b195081f6aeead619430ad38b0f0dfe4d4981252'
gem 'turbolinks'
gem 'uglifier', '>= 1.3.0'

group :development do
*   gem 'annotate'
*   gem 'awesome_print'
*   gem 'better_errors'
*   gem 'spring'