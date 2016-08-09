You have to add it to your user model or the custom one specified in a config file.

``` ruby
class User < ActiveRecord::Base
  acts_as_user
end
```

## Relations

#### Hierarchies
Return all hierarchies in which user is explicitly granted.

#### Members
Returns all memberships (`member` model) of the user

## Scopes

#### .accessible_for (user)
Returns all users accessible for the specific user
It includes all users from all resource which the user has access to.

## Methods

--- (in progress)