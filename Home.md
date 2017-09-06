We assume that one Eloquent Model is a Vuex Store, it is configured by adding the `Ifnot\LaravelVuex\Model\IsStore` trait into your Model. Jointly with the `Ifnot\LaravelVuex\ModelObserver`, all your events are broadcasted out of the box.

## Linking a Store object

Now you may want to configure the behaviour of this Broadcasting, create a new `CarStore`.

```php
use Ifnot\LaravelVuex\Model\Store;

class CarStore extends Store
{
    // Broadcasting configuration here
}
```

And specify it into your model.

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