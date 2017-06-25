Stitches provides support for structure error messages.  Consumer want these so that they can cleanly handle errors from the service you are building.  

The error format you want to send is like so:

```json
{
  "errors": [
    {
      "code": "not_found",
      "message": "No Widget with the id 4"
    },
    {
      "code": "required",
      "message": "widget-id is required"
    }
  ]
}
```

This format allows for multiple errors, provides codes to be used for basing logic, and human-readable messages for debugging.

[`Stitches::Errors`](https://github.com/stitchfix/stitches/blob/master/lib/stitches/errors.rb) is the class to do this.  There are three ways to use it in your controllers.

## Creating Errors from an Active Record

```ruby
def create
  widget = Widget.create(params)
  if widget.valid?
    render json: { widget: widget }, status: 201
  else
    render json: { errors: Stitches::Errors.from_active_record_object(widget)},
           status: 422
  end
end
```

This will introspect the errors and format them properly.

## Creating Errors from an Exception

```ruby
rescue_from ActiveRecord::NotFoundError do |ex|
  render json: { errors: Stitches::Errors.from_exception(ex) }, status: 404
end

def show
  widget = Widget.find(params[:id])
  render json: { widget: widget }
end
```

## Creating Errors by hand

Generally, you shouldn't have to do this because you are either using Active Record validations or exceptions, but you can create errors by hand like so:

```ruby
 render json: {
    errors: Stitches::Errors.new([
      Stitches::Error.new(code: "name_required", message: "The name is required")
      Stitches::Error.new(code: "numeric_age", message: "The age should be a number")
    ])
  }, status: 422
```