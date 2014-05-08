#### For AS3 (AVM2 in Shumway)
Proxy the [loadInfo.parameters object](https://github.com/mozilla/shumway/blob/9c919a7b050c1d8d98f47d5d50c49278c0f77d77/src/flash/display/LoaderInfo.js#L5) and see what properties are being read from it. The following snippet will help do that.
```
mangled.asGetProperty = asGetPropertyTrap(namespaces: Namespace [], name: any, flags: number) {
  print(name); // We get to know the flashVar name
  return Object.prototype.asGetProperty.call(this, namespaces, name, flags);
}
```


#### For AS2 (AVM1 in Shumway)
+ Variables are set [here](https://github.com/mozilla/shumway/blob/master/src/flash/display/Loader.js#L328).
+ So far, it has been observed that two calls have to be proxied :
    + [avm1GetVariable](https://github.com/mozilla/shumway/blob/master/src/avm1/interpreter.ts#L802), the argument __variableName__ can be our flashVar name if the object for which it is being accessed is **_root**.
    + [avm1_0x4E_ActionGetMember](https://github.com/mozilla/shumway/blob/master/src/avm1/interpreter.ts#L802), the variable __name__ can be a flashVar if the obj is **_root**.
