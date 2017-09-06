You followed [the quick start guide](https://github.com/Ifnot/laravel-vuex-php) and all your events are broadcasted out of the box, that's great ! But now, you may want to configure the behaviour of this Broadcasting.

All the broadcast configuration is Model dependant into a `Store` object.

## Creating a Store object

```php
use Ifnot\LaravelVuex\Model\Store;

class CarStore extends Store
{
    // Broadcasting configuration here
}
```

And link it into your model.

```php
use Ifnot\LaravelVuex\Model\IsStore;
use Illuminate\Database\Eloquent\Model;

class Car extends Model
{
    use IsStore;
    public $store = CarStore::class;
}
```

## Configuring the Store object

Simply create methods into your `Store` corresponding to your desired configuration. You can also take a look at [the default implementation of the `Store`](https://github.com/Ifnot/laravel-vuex-php/blob/master/src/Model/Store.php).

### Data and relations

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
// Set when no events should be sent (same behaviour of the laravel
// broadcastWhen event method)
public function broadcastWhen()
```

### Client and communication

```php
// Set the Vuex Store namespace name on the client side(or the modules 
// namespace name).
public function getNamespace()
```

```php
// Set the Vuex Store State name on the client side.
public function getState()
```
> See [Optimize events by segmenting your states](#) (todo).

```php
// Set the channel used for this model
public function broadcastOn()
```
> The behaviour is the same of the laravel broadcastOn event method. You can also use PrivateChannel, See : [Laravel : Authorizing Channels](https://laravel.com/docs/5.5/broadcasting#authorizing-channels).