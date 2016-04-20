# Installation
Add this line to your application's Gemfile:

```ruby
gem 'treelify'
```

And then execute:

    $ bundle

To create initials migrations and necessary files run:
```
rails g treelify:setup
```

This will create for you:

1. Migrations:
  - `treelify_create_users`
  - `treelify_create_hierarchis`
  - `treelify_create_memberships`
2. Configuration file in `config/initializers/treelify`
3. Default `User` model (optional)


# Usage
The only think you have to do is mark models to be one of part of Treelify.

You can use 2 available markers:

1. `acts_as_user`
2. `acts_as_resource`

## Acts as user
For your current `User` model or freshly generated one, add or check if exist, `acts_as_user` marker.
``` ruby
class User < ActiveRecord::Base
  acts_as_user
end
```

> For more information about `acts_as_user` check this page: [ LINK_TO_THE_DOCUMENTATION ]

## Acts as resource
For all models that you want to be accessible for users add `acts_as_resource`.
``` ruby
class Project < ActiveRecord::Base
  acts_as_resource
end
```

You can also generate a new resource with:
```
rails g treelify:resource [resource_name]
```

> For more information about `acts_as_resource` check this page: [ LINK_TO_THE_DOCUMENTATION ]