To generate a new resource you can use:
```
rails g monarchy:resource [resource_name]
```
or add to an existing model `acts_as_resource`, eg:
```ruby
class Resource < ActiveRecord::Base
  acts_as_resource
end
```

##### - Options
You can pass an options to `acts_as_resource`:
- `parent_as: :association_name`

  This let you directly assign parent when you assign an association,
  eg:
  ``` ruby
  class Task << ActiveRecord::Base
    acts_as_resource parent_as: :project
    belongs_to: :project
  end

  task.update(project: Project.last)
  task.parent  # returns Project.last
  ```

## Methods

#### #parent
You can easily assign parent by using `parent=` method, eg:
``` ruby
resource.parent = Project.last
```
and read value by using `parent` method:
``` ruby
resource.parent   # returns Project.last
```

Parents can be only models that have `acts_as_resource`

#### #children
You can easily assign children by using `children=` method, eg:
``` ruby
resource.children = [child1, child2, child3]
```
and read value by using `parent` method:
``` ruby
resource.children   # returns [child1, child2, child3]
```
Children can be only models that have `acts_as_resource`

#### .accessible_for
You can select all resources accessible for specyfic user by using scope: `accessible_for`, eg:
``` ruby
Resource.accessible_for(current_user)   # returns [resource1, resource2, resource5]
```

## Scopes

#### .in
You can select all resources scoped into another by using scope: `in`, eg:
``` ruby
Resource.in(Project.first) # returns [resource1, resource5]
```
It will returns for you all `resources` which parent is `Project.first`

## Relations

#### members
Return all members explicitly granted to the resource.

#### users
Returns all users which have been granted explicitly to the resource.

#### hierarchy
Returns a hierarchy model of the resource. (DO NOT USE UNLESS IS NECESSARY)

## Flags
Every class which is actually the resource (`acts_as_resource`) has a flag available.
### acting_as_resource?
If model class has `acts_as_resource` it returns `true` otherwise method is undefined.