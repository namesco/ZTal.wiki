The PHPTAL developers have accepted a pull request enabling TALES to be namespaced, but that's not yet released, so in the meantime you'll need to patch your copy of PHPTAL 1.2.2 to use the ZTal TALES and Macros.

The patch accepted onto the PHPTAL project can be [viewed here](http://github.com/pornel/PHPTAL/commit/2472ae1a7d21999881c548b443a5cecbe945895d), and applies to the `compileToPHPExpressions` function. Four backslashes need to be added the the `preg_match` pattern, changing it from `'/^([a-z](?:[a-z0-9._-]*[a-z0-9])?):(.*)$/si'` to `'/^([a-z](?:[a-z0-9._\\\\-]*[a-z0-9])?):(.*)$/si'`.

That's it!