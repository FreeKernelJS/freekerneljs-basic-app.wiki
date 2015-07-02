# Adding A New Service

Services are modules that supply different services (obviously) to the application: it could be used as utilities, and to organize and share code across your app.  
In AngularJS language it could be some kind of [a provider](https://docs.angularjs.org/guide/providers), a service, or a factory.

All Widgets are located inside the `src` folder under `widgets`: `app/src/widgets`.  
For easy maintenance we recommend to separate Widgets in different folders, where each folder has a corresponding name with the Widget purpose.  
For example, the Widget that displays and manages the Navbar component will be located under `widgets/navbar`.  
For full details about the App structure: [App structure in details](https://github.com/FreeKernelJS/freekerneljs-basic-app/wiki#structure).

> This template was built with [AngularJS](https://docs.angularjs.org/api), so you must have a knowledge about how to work with this framework.

### To create a new Widget follow these steps:
1. **Create a new folder** under `app/src/widgets` and give it a descriptive name. This name will be used as the URL to the Widget files so no spaces are allowed.
2. Inside the new Widget folder, **create two files**: `template.html` - which will contain the HTML structure, and `module.js` - where you write all the logic to manage the template. To make it easier - copy those files from another Widget folder and just change the name of the module and the directive inside `module.js`.
3. **Require the new Widget for this App**: 
  1. Open `app/app.js`.
  2. Add the URL to the new Widget inside the array that lists all the other required Widgets.
4. **Add the new Widget to the injection dependencies list**, so the module will be loaded when the app is bootstrapping, and the Widget will be available from all other View's templates: 
  1. Open `app/src/app.module.js`.
  2. Add the new Widget module name into the list.