在对象中如果存在匿名函数, 当对象被销毁时, 匿名函数不会被自动回收.
需要自行手动调用 `gc_collect_cycles()` 执行强制回收.

```php
class a {
  private $call;
  public function __construct() {
      $this->call = function () {};
  } 
}

for($i = 0 ; $i < 10 ; $i++) {
  $a = new a;
  echo "Usage: " .memory_get_usage() . "\n"; //数值越来越大
  //gc_collect_cycles();
}
```