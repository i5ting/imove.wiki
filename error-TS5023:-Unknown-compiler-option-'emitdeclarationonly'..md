```
➜  core git:(0.3.x) ✗ npm run watch

> @imove/core@0.3.5 watch /Users/i5ting/workspace/github/iMove/packages/core
> watch 'npm run build' ./src

> Watching ./src

> @imove/core@0.3.5 build /Users/i5ting/workspace/github/iMove/packages/core
> rollup -c & npm run declare-type


> @imove/core@0.3.5 declare-type /Users/i5ting/workspace/github/iMove/packages/core
> tsc --emitDeclarationOnly

error TS5023: Unknown compiler option 'emitdeclarationonly'.
```

此时是ts版本太低。

```
➜  core git:(0.3.x) ✗ npm i -g typescript
/Users/i5ting/.nvm/versions/node/v12.13.0/bin/tsc -> /Users/i5ting/.nvm/versions/node/v12.13.0/lib/node_modules/typescript/bin/tsc
/Users/i5ting/.nvm/versions/node/v12.13.0/bin/tsserver -> /Users/i5ting/.nvm/versions/node/v12.13.0/lib/node_modules/typescript/bin/tsserver
+ typescript@4.1.3
added 1 package from 1 contributor in 2.103s
➜  core git:(0.3.x) ✗ tsc --version
Version 4.1.3
```