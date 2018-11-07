Welcome to our Fontana Regional Library developer wiki. This is a **work in progress**, but the goal is to create just the right amount of documentation to onboard folks into our suite of projects. 

* [Getting Started](https://github.com/fontana-regional-library/frl/wiki/Getting-Started) - setting up your developer environment, learning our workflow, and understanding how various apps work together at a high level.
* [Troubleshooting NPM](https://github.com/fontana-regional-library/frl/wiki/Troubleshooting-NPM)

## Feathers Design System
* [How to use a local version of the design system in an application](https://github.com/fontana-regional-library/frl/wiki/How-to-use-a-local-version-of-the-design-system-in-an-application)

### Feathers Gotchas
Feathers includes a sandbox as well as a self-documenting tool, I think they spin-up as localhost:8080 and localhost:6060 respectively. The main drawback about the sandbox area is that while in tawny-owl-nuxt we can literally just use whole components / templates from Feathers (e.g., `<Index />`), we _can't_ use the API calls and various methods found in the Vuex store. I forget the exact path of the store off the top of my head, because I have it tied to a macro, but it's -- I think -- src/store/index.js. These are all the calls to our data-provider (WordPress), and the various methods used to retrieve and change that data.

If we end up making an api change in feathers, that's really the only thing we really have to carry over manually to tawny-owl-nuxt.