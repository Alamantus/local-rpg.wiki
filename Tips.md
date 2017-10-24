Here are some tips to help out with the development process in no particular order.

### Use [Yarn](https://yarnpkg.com)
Yarn is a package manager that improves NPM by caching previously-used dependencies for faster and/or offline use and splitting out dependencies in `node_modules` so they can be re-used among packages instead of potentially duplicating the same dependencies. It also makes updating things a little nicer, i.e. `npm install --save store` vs `yarn add store`.

### Use Git hooks
Add a `post-checkout` and a `post-pull` file to your `local-rpg/.git/hooks` directory with this as its contents:  

```
#!/bin/sh
yarn
```

This will make sure that every time you pull or change branches, you will have the right packages installed because Git will automatically run `yarn` as soon as it finishes.