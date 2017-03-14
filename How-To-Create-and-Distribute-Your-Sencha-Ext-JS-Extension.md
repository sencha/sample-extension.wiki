# How To Create and Distribute Your Sencha Ext JS Extension

1. Create a Sencha workspace by running the following command:
```
sencha -sdk /path/to/extjs/sdk/folder generate workspace /path/to/workspace/folder
```

2. Extensions shall be distributed as Sencha Package. Generate your package, say, `ext-easy-button`, by running the following command:
```
sencha generate package ext-easy-button
```

This will create `ext-easy-button` folder inside `packages/local` folder of the workspace. Following are some of the important folders:

* `licenses` - Contains all the licenses under which the package is being distributed.
* `resources` - Static resources (typically has images folder)
* `sass` - Container for styling code
* `src` - Shall contain package source code

With this, you have your package in place. Now, let us create a sample example to showcase the package.

3. Create `examples` folder. This folder shall have one or more example applications.

4. Generate example application by running the following command:
```
sencha generate app -ext -classic EB examples/easy-button-classic
```

5. Add `.gitignore` file to the workspace folder to ignore `build` and `ext` folders.

6. Add some nice `README.md` instruction. Refer to this example [README.md](https://github.com/sencha/sample-extension/blob/master/README.md)

7. Commit the workspace folder into GitHub public repo. **Your repo is ready to be shared on Sencha Market.**