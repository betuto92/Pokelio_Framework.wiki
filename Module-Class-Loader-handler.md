* Create a new class Loader for the module. This is:
 * Create a new folder named Loader under the Classes folder of module
 * Create a new php file under that folder named Loader.php
 * Paste the code below into the new created file, inserting the name of your module in the places (4 places) where ``YourModule`` is

```
<?php
class YourModule_Loader{
    public static function setLoader(){
        spl_autoload_register('YourModule_Loader::YourModuleLoaderFunction');
    }
    public static function YourModuleLoaderFunction($class){
        //TODO: PLace your class loading code here
        //...
        //...
    }
}
```