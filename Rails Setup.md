## Rspec
1. Install Rspec using documentation: https://github.com/rspec/rspec-rails
2. remove `--warnings` from **.rspec** file

## Factory Girl
1. Install using documentation: https://github.com/thoughtbot/factory_girl_rails
2. Add to rails_helper.rb

<code>Include Factory Girl syntax to simplify syntax from: FactoryGirl.create(:category, name: "Comedy")) to: create(:category, name: "Comedy"))
  config.include FactoryGirl::Syntax::Methods
</code>

## Default Gemset


