In both the cases, we are working on **AST** for static analysis

#### For AS2
+ **Sample** : [Here](http://pastebin.com/PCHBc45m)
+ Best way is to analyze [here](https://github.com/cure53/Flashbang/blob/master/shumway/src/avm1/analyze.ts#L77)
+ **Commit** : [Here](https://github.com/cure53/Flashbang/commit/e119a975d311be346d8affce912b68f55249376b)

METHOD :

+ Keep track of ConstantPool & stack pushes.
+ Look out of ActionGetMember, observe the stack if **_root** property is accessed.

#### For AS3 (Incomplete)
+ **Sample 1** : [Here](http://pastebin.com/VSZZGZ0y)
+ **Sample 2** : [Here](http://pastebin.com/MfZZDMQd)
+ **Commit** : [Here](https://github.com/cure53/Flashbang/commit/d61b89d78bb1a58fff3772f2517ad1b6583c2021)

METHOD :

+ Keep track of calls to LoaderInfo and successive calls to parameters and its properties