1. Add to your Gemfile:

   ```ruby
   gem "stitches"
   ```
1. Install

   ```
   > bundle install
   ```
1. Setup RSpec if you haven't already

   ```
   > bin/rails generate rspec:install
   ```
1. Setup Apitome (which serves up your API documentation)

   ```
   > bin/rails generate apitome:install
   ```
1. Run the stitches generator

   ```
   > bin/rails generate stitches:api
   ```
1. Finally, run DB migrations, since Stitches created a table you'll need

   ```
   > bundle exec rake db:migrate
   ```

You are now ready to [[write your first API|Writing an API Method]].  You  might also want to know [[what all that just did|Features of Stitches]]
