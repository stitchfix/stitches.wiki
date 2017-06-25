Stitches will scaffold a basic "ping" endpoint as well as a test for it in `spec/acceptance`.  That test uses [rspec_api_documentation](https://github.com/zipmark/rspec_api_documentation) to both run a real test, and produce working documentation.

In a Stitches app, the tests that would normally be in a controller test or integration tests should be in `spec/acceptance`.  You typically don't need to write a controller test unless your controller is doing too much stuff, [[which it shouldn't be|Writing an API Method]].

Follow the example in the ping acceptance test.  The main things you want to do in the test are:

* Assert that the JSON format coming out is correct.
* Assert that basic error handling is working
* Document the features of your API

To that end, the string given to `example` should be short:

```ruby
get "/api/orders" do
  example "List" do 
  end
end

post "/api/orders" do
  example "Create" do
  end
  example "Create (with errors)" do
  end
end

# etc.
```

## Other Testing Tips

* Do not test JSON serialization in a unit test.  The part of your app that deals with JSON formats is the controller, and you are testing that with acceptance tests, so test the format there
* Consider supporting Consumer-driven contracts via [Pact](https://github.com/realestate-com-au/pact)
