#### Extraction of flashVar names for AS3 (AVM2 in Shumway)
Proxy the [loadInfo.parameters object](https://github.com/mozilla/shumway/blob/9c919a7b050c1d8d98f47d5d50c49278c0f77d77/src/flash/display/LoaderInfo.js#L5) and see what properties are being read from it. The following snippet will help do that
```
mangled.asGetProperty = asGetPropertyTrap(namespaces: Namespace [], name: any, flags: number) {
  print(name); // We get to know the flashVar name
  return Object.prototype.asGetProperty.call(this, namespaces, name, flags);
}
```
