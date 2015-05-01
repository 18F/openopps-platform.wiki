## Server Side Configuration Notes
i18n works on the server side (from the Sails portion of the app) with one major change to using it in the backbone portion. The only issue is that from the **api** area of the code, i18n detects the language as "dev" and then cannot find a valid translation file. This causes no js errors, but produces no output when calling **i18n.('foo')** . 

If you specify a translation file path, as below, it works as expected:

```
var i18n = require('i18next');
var option = { resGetPath: process.cwd()+'/assets/locales/en-US/translation.json', debug: true };
i18n.init(option);
```

The problem then lays in determining the appropriate language at run time.

Also, passing { debug: true} to the **i18n,init()** will often produce some useful output if server side i18n isn't working as expected.
