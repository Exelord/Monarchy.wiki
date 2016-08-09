# Configuration file

You can configure Monarchy in `config/initializers/monarchy.rb` file. All available configuration options are already there and waiting for your orders.

``` ruby
Monarchy.configure do |config|
  config.default_role.name = :guest
  config.default_role.level = 0
  config.default_role.inherited = false

  config.member_class_name = 'Monarchy::Member'
  config.role_class_name = 'Monarchy::Role'
  # config.user_class_name = 'User'

  # config.member_force_revoke = true
  # config.restricted_role_names = ['member']
end
```

## Default_role:
  - `role_name` - `symbol` - Name of the default role is using during granting and revoking user. Keep it simple.
  - `level` - `integer` - This is level of accessibility. Higher level means more important and with bigger access. We highly recommending to setup this value to `0`
  - `inherited` - `boolean` - Should this role be inherited for children of the resource? In most cases default role shouldn't be inherited due to security.

## Custom classes:
- `member_class_name` - `String` - Name of custom member class (if you wish to override or add some custom methods to Member model). **Remember to add `acts_as_member` to the custom model.**
- `role_class_name` - `String` - Name of custom role class (if you wish to override or add some custom methods to Role model). **Remember to add `acts_as_role` to the custom model.**
- `user_class_name` - `String` - Name of user model. **It is required!**


## Access control:
- `member_force_revoke` - `boolean` - After destroying member, delete all members for that user below the member's resource. `false` by default

- `restricted_role_names` - `Array of Strings` - Experimental. Do not inherit access from this roles