* [Tips Upgrading to current 2.x stable](Tips-Upgrading-to-CakePHP-2.x-3.x)
* [Upgrading-Notes-for-CakePHP-3.x](Upgrading-Notes-for-CakePHP-3.x)

## Upgrading Checklist 2.x => 3.x

* Both links above have been read
* No more deprecated usage (Set => Hash etc)
* [Shim Plugin](https://github.com/dereuromark/cakephp-shim/tree/2.x) is fully hooked in and helps with deprecation
* All possible Upgrade shell commands from this repo (Upgrade, Correct and possibly MyUpgrade shell - for the latter please always look into the code first and possibly adjust to your use case) have been run.

It should still be a fully functional up to date CakePHP 2.x app.

Now the fun part:
* Adjust composer and libs
* Run the [Upgrade app](https://github.com/dereuromark/upgrade) (Yes, I have an enhanced version of it).

Now manually adjust all broken pieces until the website and the tests are OK again.
Then you can (but don't have to - no hurries) start to slowly remove/replace shim functionality.