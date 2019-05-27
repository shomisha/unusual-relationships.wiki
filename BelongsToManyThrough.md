### BelongsToManyThrough

The `BelongsToManyThrough` relationship is basically a distant `many-to-many` relationship which consists of a `one-to-many` and a `many-to-many` relationship between the related entities, and another intermediate entity.

For example, let us imagine that we have the entities `Team`, `Employee` and `Task`. So a `Team` can obviously have more than one member (`Employee`), and that member can belong only to a single team. This is the `one-to-many` relationship.

Then we introduce the `Task` entity. So a `Task` can be performed by multiple `Employees`, but at the same time an `Employee` can perform multiple tasks. And this is the second part of our `BelongsToManyThrough`, the `many-to-many` relationship.

You can see a visual representation of the relationships in the ER diagram below:

![BelongsToManyThrough ER diagram](https://raw.githubusercontent.com/shomisha/unusual-relationships/master/img/BelongsToManyThrough.png)

In a Laravel setup we would have three models to represent the described structure, and that would look like this:

```php
class Employee extends Model
{
  public function team()
  {
	  return $this->belongsTo(Team::class);
  }

  public function tasks()
  {
	  return $this->belongsToMany(Task::class);
  }
}

class Task extends Model
{
    public function employees()
    {
    	return $this->belongsToMany(Employee::class);
    }
}

class Team extends Model
{
  public function members()
  {
	  return $this->hasMany(Employee::class);
  }
}
    
```

And that works just fine up to the point where we need to see which teams are occupied with which tasks. Obviously, we could load all the team members with their tasks and then extract the unique tasks from the returned collections, but that seems complicated and redundant. Wouldn't it be nicer if we could simply load the tasks as a relationship directly? Yes, yes it would. And yes, yes we can!

In order to load the tasks directly from a `Team` instance we can utilize the `belongsToManyThrough` relationship from this package and do that in a single line, and more importantly, with a single query.

```php
class Team extends Model
{
    public function members()
    {
    	return $this->hasMany(Employee::class);
    }
    
    public function tasks()
    {
    	return $this->belongsToManyThrough(Task::class, Employee::class);
    }
}
```

***Note:** you are **not obliged to have the through relationship defined** in order to use the `belongsToManyThrough` method. In other words, the `tasks()` method can work perfectly fine on the `Team` model from the example even without the `members()` relationship method being defined.

In the example, the first argument passed is the model we want the parent model to be related to, and the second argument is the model through which the related models can establish a connection.

### Overriding database identifiers

The previous examples are created with the assumptions that the pivot table and all the foreign keys are created using the conventions Laravel works in. In such a situation it is enough that you provide the `belongsToManyThrough` with the related and through `Model` class names and everything else is configured out of the box.

You can read more about Laravel's database conventions on [Laravel's relationships docs](https://laravel.com/docs/5.8/eloquent-relationships), however the identifiers generated for the above example used, provided none were overridden, would be:
 * The pivot table between the `Employee` and `Task` models: `employee_task`
 * Foreign key for the `Employee` model: `employee_id`
 * Foreign key for the `Task` model: `task_id`
 * Foreign key for the `Team` model: `team_id`

If you are in a situation where this structure does not suite your needs, you are free to override the names of all the keys and table names in the method call like this:
```php
public function tasks()
{
	return $this->belongsToManyThrough(Task::class, Employee::class, 'team_id', 'employee_task', 'task_id', 'employee_id');
}
```

***Note:** the values entered here match with the convention, when overriding you would input different strings.

The arguments in this method call represent the following:
1. `Task::class` => the name of the model we want to relate to. **This argument is mandatory.**
2. `Employee::class` => the name of the model we are establishing the relationship through. **This argument is mandatory**
3. `'team_id'` => the ID of the parent model (`Team`) on the through table (`Employee` model's table). This argument is **not** mandatory.
4. `'employee_task'` => name of the pivot table between the through (`Employee`) and the related (`Task`) models. This argument is **not** mandatory.
5. `'task_id'` => name of the foreign key of the related model on the pivot table. This argument is **not** mandatory.
6. `'employee_id'` => name of the foreign key of the through model on the pivot table. This argument is **not** mandatory.