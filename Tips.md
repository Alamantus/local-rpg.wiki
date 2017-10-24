Here are some tips to help out with the development process in no particular order.

### Use Git hooks
  Add a `post-checkout` and a `post-pull` file to your `local-rpg/.git/hooks` directory with this as its contents:  

```
#!/bin/sh
yarn
```

This will make sure that 