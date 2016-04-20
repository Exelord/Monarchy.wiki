You can configure Treelify in `config/initializers/treelify.rb` file.

``` ruby
Treelify.configure do |config|
  config.default_role.name = :guest
  config.default_role.level = 0
  config.default_role.inherited = false
end
```

At this moment you can configure default role, which is necessary, for properly working Treelify.