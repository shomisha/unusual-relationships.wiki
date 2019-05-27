# Usage

After installing this package via Composer using it is incredibly simple. 

In order to enhance your `Models` with the methods for unusual relationships all you have to do is have it use the 
`Shomisha\UnusualRelationships\HasUnusualRelationships` trait. 
That will allow you to use the 
`belongsToManyThrough(Model $related, Model $through)` and `hasManyThroughBelongsTo(Model $related, Model $through)` methods and access 
your model's related instances with them.

```php
namespace App\Models;

use Shomisha\UnusualRelationships\HasUnusualRelationships;

class Employee extends Model {
    public function tasks() 
    {
        return $this->belongsToMany(Task::class);
    }
    
    public function office()
    {
        return $this->belongsTo(Office::class);    
    }
    
    public function boss() 
    {
        return $this->belongsTo(Boss::class);
    }
}

class Office extends Model
{
    public function tenants()
    {
        return $this->hasMany(Employee::class);    
    }
}

class Boss extends Model {
    use HasUnusualRelationships;

    public function employees() 
    {
        return $this->hasMany(Employee::class);
    }
    
    public function tasks()
    {
        return $this->belongsToManyThrough(Task::class, Employee::class)
    }
    
    public function offices()
    {
        return $this->hasManyThroughBelongsTo(Office::class, Employee::class);
    }
}
```

The method definitions provided above contain only the mandatory arguments, however you are able to override the names of the keys used in your database.
This overriding can be done through optional parameters and depends on the relationship you are using. 
You can read more about optional parameters on our wiki pages dedicated to the relationships. If you do not override any of the keys, Laravel's prescribed convention will be used to generate key names.

The relationships we implement using this package are fully functional as any other Laravel relationships. You may constrain them, eager or lazy load them, eager load them using dot-notation, use them in API resources as conditionals and perform any action on them that you would on a native relationship. If you are not familiar with Laravel's relationship and not sure what you can do with them please take a look at the [official documentation page for them](https://laravel.com/docs/5.8/eloquent-relationships).

More information about the relationships and their respective methods can be found on our [BelongsToManyThrough](https://github.com/shomisha/unusual-relationships/wiki/BelongsToManyThrough)
and [HasManyThroughBelongsTo](https://github.com/shomisha/unusual-relationships/wiki/HasManyThroughBelongsTo) wiki pages.
 