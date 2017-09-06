You followed [the quick start guide](https://github.com/Ifnot/laravel-vuex-php) and all your events are broadcasted out of the box, that's great ! But now, you may want to configure the behaviour of this Broadcasting, create a new `CarStore`.

## Linking a Store object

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