This type involves the capturing flashVars when they are accessed during runtime. So, unless a variable is accessed, it cannot be caught by this method. The following methods describe the implementation details

#### For AS3 (AVM2 in Shumway)
Proxy the [loadInfo.parameters object](https://github.com/mozilla/shumway/blob/9c919a7b050c1d8d98f47d5d50c49278c0f77d77/src/flash/display/LoaderInfo.js#L5) and see what properties are being read from it. The following snippet will help do that.
```
mangled.asGetProperty = asGetPropertyTrap(namespaces: Namespace [], name: any, flags: number) {
  print(name); // We get to know the flashVar name
  return Object.prototype.asGetProperty.call(this, namespaces, name, flags);
}
```

Commit : https://github.com/cure53/Flashbang/commit/9895d53edbc72b62463cb4deebc6cbbaff7ae9b3


#### For AS2 (AVM1 in Shumway)
+ [avm1GetVariable](https://github.com/mozilla/shumway/blob/master/src/avm1/interpreter.ts#L802), the argument __variableName__ can be our flashVar name if the object for which it is being accessed is **_root**.
+ [avm1_0x4E_ActionGetMember](https://github.com/mozilla/shumway/blob/master/src/avm1/interpreter.ts#L802), the variable __name__ can be a flashVar if the obj is **_root**.

In both the above cases check has to ensure two things : 
+ The obj is **_root**
+ The property being accessed is not a real one, i.e it doesn't exist already :P
```
isAS2MovieClip(scope) && (as2ResolveProperty === null)
```

Commit : https://github.com/cure53/Flashbang/commit/91281adee0a1f7ed8fb8b9fa42ed5544d6b55081