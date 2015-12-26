and beyond.. including the removal of deprecated functionality.

The following can be taken into consideration for 2.x development. It outlines the deprecations (which would still work in 2.x of course) and what the correct future-proof version would be (if applicable).
So if you already include that now (for free), it will save time and money later.
Often times the new functionality is also less error-prone.

### Set => Hash

#### The following methods are 1:1 the same and can just be replaced

* filter()
* numeric()
* flatten()
* expand()
* remove()
* insert()

#### The following methods have changed requirements
(Make sure you got test cases around the former and expected functionality)

* merge()
  - At least two arguments are now necessary
  - Strings are not allowed anymore (arguments must be arrays)
* extract()
  - Param order is now `extract($data, $path)` (switched).
  - Path syntax for `/Foo/bar` is now `{n}.Foo.bar`, etc
  - The highest risk of breaks due to a completely different (but now more consistent) access
* apply()
  - `apply($path, $data, $callback, $options = array())` is now `apply(array $data, $path, $function)` and suggests possible breaks due to different method signatures on top.
* check()
  - Failing tests around empty arrays (`Hash::check($set, array())`) suggest possible breaks
* sort()
  - Failing tests around `sort($a, '{n}.{n}', 'asc');` suggest possible breaks
* combine()
  - Failing tests suggest possible breaks
* format()
  - `format($data, $format, $keys)` is now `format(array $data, array $paths, $format)`.
    So param 2 and 3 have been switched pretty much.
* Failing tests in `testWritingWithFunkyKeys()` suggest possible breaks around insert()/extract()/remove()/check() combinations
* combine()
 - First param must always be an array now.
* map()
  - Always expects a second param now
  - Quite a different method signature / API suggest possible breaks
* normalize()
  - A different method signature / API suggests possible breaks
* nest()
 - Failing tests suggest possible breaks

#### The following methods are not available anymore 
They now need to be provided in app oder plugin code

* countDim() - You can use [Utility::countDim()](https://github.com/dereuromark/tools/blob/master/Lib/Utility/Utility.php#L450)
* classicExtract()
* reverse()
* matches()
* enum()
* pushDiff()

Tip: You could copy-and-paste the old Set class into your app/plugin and remove all methods except for these few to provide a quick way of BC.


### Model::save()
```php
// Cake2
public function save($data = null, $validate = true, $fieldList = array()) {}
// Cake3
public function save(EntityInterface $entity, array $options = []) {}
```
The $validate/$fieldList param combination is already deprecated in 2.x and can be replaced by a simple array that looks just like the Cake3 way.
So you can replace any `save($data, $trueFalse, $fieldList)` already by `save($data, array('validate' => $trueFalse, 'fieldList' => $fieldList)` and save yourself the trouble later.

### Model::saveField()
This method will not be available anymore in 3.x. You need to then either wrap it yourself or use save() directly. I already start to not use it anymore in 2.x.

### Model::field()
This method will not be available anymore in 3.x. You can load a partially populated entity instead.

### ->id
Try to avoid using `$Model->id = ...` + `$Model->save()` or `$Model->saveField()` etc.
This is not future proof either and looks a bit off in 2.x without entities.
It's better to include the id in the array data to pass to save():

    $Model->save(array('id' => 1, 'name' => 'foo'));

For reading the last stored id, it's fine to use it, though:

    $Model->save($data);
    $id = $Model->id;

### recursive
Drop all `recursive` usage in your whole app and set it to -1 in your AppModel.
Then use `contain` and the Containable behavior to opt-in all required models.
This will make the ugprade process to 3.x way easier.

### FormHelper

- 3.0: `end() can no longer make buttons. You should create buttons with button() or submit()`.
  So it is best to already do that for your 2.x code right away. Keeping end() empty makes the upgrade smoother.

### CakeNumber / NumberHelper
- Always use `format()` with `$options` as an array.

### CakeTime / TimeHelper
- Always use `timeAgoInWords()` with `$options` as an array.
- Since 3.x internally uses [Carbon](https://github.com/briannesbitt/Carbon), you can already start using it in 2.x projects, as well.

### HtmlHelper
Simplify the usage of css() to always use `$options` as an array and as 2nd param:
```php
echo $this->Html->css($script, $options);
```
Some older scripts might still use the deprecated `$this->Html->css($script, $rel, $options);` etc.

### Xml
- 3.0: `Xml::build() now requires $options to be an array`.
  So it is best to already do that for your 2.x code right away.

### Request
- Cake3.x uses "mobiledetect/mobiledetectlib" internally - so it might make sense to start
using that for 2.x, as well, if such functionality beyond the core code is required.

### Debug mode
`Configure::write('debug', $bool)` does not support 0/1/2 anymore in CakePHP3.0.
Make sure you are not using strict checks here in 2.x where possible - then it will be flawlessly upgradable:
```php
if (Configure::read('debug')) {}
if (!Configure::read('debug')) {}
```

### Flash messages
They will be extracted from the session component/helper in 3.x, so it might make sense to also do that already.
I wrote a Flash component + helper in my Tools plugin to easily shim that in 2.x

### View/templates/elements
In general the view level ctps should have as less static class access as possible. 
All those should be wrapped via helper wrappers.
Otherwise those view files will need a lot of "use" statements at the top in 3.x - as each of those statements
only lives in the respective file.
To avoid that wrapping them via helper makes the access as easy as one was used to in 2.x - doing that already in 2.x will make any transition smoother - and also testing a little bit easier.

An exception might be stuff like Configure::read(), which you can easily keep using `class_alias()` in your bootstrap in 3.x.

### App::uses()
Make sure you move all those calls to the top of the file. They should be the very first thing, as only the (future) namespace may top them.
