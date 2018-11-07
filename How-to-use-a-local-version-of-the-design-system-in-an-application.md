Let's say you made some changes or added a new component that isn't yet part of the published release. You still can see how this new component or these changes behave in an app that uses the design system with the following steps.

1. First thing's first, while you've been able to see the component working in the design system, we need to compile them for use. In feathers, run `npm run build:system`. This will generate new files in the `dist` directory, which is what other applications end up downloading when they install Feathers through npm.

2.  In the application (say, tawny-owl-nuxt), locate the `feathers-design-system` line in `package.json` and replace the version number with the *path to the directory on your local machine*. For instance, it might look like:

```
"feathers-design-system": "file:/Users/irref/Local Sites/feathers-design-system",
```

3. Run `npm install` in the application. If the path is right, it should add feathers-design-system from your local system as oppose to an npm registry (which is where it lives in production). This should be all you need to change.

4. After installation, running the application in dev mode or compiling it for production should work normally.