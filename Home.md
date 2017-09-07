You followed [the quick start guide](https://github.com/Ifnot/laravel-vuex-php) and all your events are broadcasted out of the box, that's great ! But now, you may want to configure the behaviour of this Broadcasting.

All the broadcast configuration is Model dependant into a `Store` object.

## Creating a Store object

```php
use Ifnot\LaravelVuex\Model\Store;

class CarStore extends Store
{
    // Broadcasting configuration goes here
}
```

And link it into your model.

```php
use Illuminate\Database\Eloquent\Model;

class Car extends Model
{
    public $store = CarStore::class;
}
```

## Configuring the Store object

Simply create methods into your `Store` corresponding to your desired configuration. You can also take a look at [the default implementation of the `Store`](https://github.com/Ifnot/laravel-vuex-php/blob/master/src/Model/Store.php).

```php
// Configure the way your model is converted to an array into the events.
public function toArray(Model $model)
```
> See [Converting your models, good practices](#) (todo).

```php
// Set the relation to cascade changes
public function getCascadeRelations()
```
> See [Refresh relations by Cascade broadcasts](#) (todo).

```php
// Set witch broadcast to do for this object
public function getBroadcasts()
```
> See [Custom broadcasts](#) (todo).