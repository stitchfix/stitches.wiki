1. Add the following to your Gemfile:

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

## Upgrading from an older version of Stitches

If you have used stitches before, the `enabled` field was added to `ApiClients`, and you need to add that field to your database.  You can do this by running the included generator:

```
rails g stitches:add_enabled_to_api_clients
```

And then:

```
rake db:migrate
```

## Test the install

In your app run:

```
rake generate_api_key[some_name_you_pick]
```

Then follow the instructions it outputs.

If you are doing this locally and get an error like the following:

> WEBrick::HTTPStatus::LengthRequired

that's because WEBrick doesn't want an empty body. Throw on a `-d ''` to the end of the command.

