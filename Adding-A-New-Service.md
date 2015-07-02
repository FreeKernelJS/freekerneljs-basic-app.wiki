# Adding A New Service

Services are modules that supply different services (obviously) to the application: it could be used as utilities, and to organize and share code across your app.  
In AngularJS language it could be some kind of [a provider](https://docs.angularjs.org/guide/providers), a service, or a factory.

All Services are located inside the `src` folder under `services`: `app/src/services`.  
For full details about the App structure: [App structure in details](https://github.com/FreeKernelJS/freekerneljs-basic-app/wiki#structure).

> This template was built with [AngularJS](https://docs.angularjs.org/api), so you must have a knowledge about how to work with this framework.

### To create a new Service follow these steps:
1. **Create a new file** inside `app/src/services` and give it a descriptive name.
3. **Require the new Service for this App**: 
  1. Open `app/app.js`.
  2. Add the URL to the new Service inside the array that lists all the other required Services.
4. **Add the new Service to the injection dependencies list**, so the module will be loaded when the app is bootstrapping, and the Service will be available from all other modules: 
  1. Open `app/src/app.module.js`.
  2. Add the new Service module name into the list.