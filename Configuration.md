# Configuration file

You can configure Treelify in `config/initializers/treelify.rb` file. All available configuration options are already there and waiting for your orders.

# Default Role

``` ruby
Treelify.configure do |config|
  config.default_role.name = :guest
  config.default_role.level = 0
  config.default_role.inherited = false
end
```

#### Options:
 `default_role`:
  - `role_name` - Name of the default role is using durning granting and revoking user. Keep it simple.
  - `level` - This is level of accessibility. Higher level means more important and with bigger access. We highly recommending to setup this value to `0`
  - `inherited` - Should this role be inherited for children of the resource? In most cases default role shouldn't be inherited due to security.


