# Adding A New Page

Each page in the application is being represented by a single view.  
Each view has (at least) one HTML template which contains the structure of the page, and a controller to manage actions and logic on that structure.

All views are located inside the `src` folder under `views`: `app/src/views`.  
For easy maintenance we recommend to separate views in different folders, where each folder has a corresponding name with the view purpose.  
For example, the view that represents the home page will be located under `views/home`.  
For full details about the App structure: [App structure in details](https://github.com/FreeKernelJS/freekerneljs-basic-app/wiki#structure).

> This template was built with [AngularJS](https://docs.angularjs.org/api), so you must have a knowledge about how to work with this framework.

#### To create a new view follow these steps:
1. **Create a new folder** under `app/src/views` and give it a descriptive name. This name will be used as the page URL so no spaces are allowed.
2. Inside the new view folder, **create two files**: `template.html` - which will contain the HTML structure, and `controller.js` - where you write your code for view module and controller. To make it easier - copy those files from another view folder and just change the name of the module and the controller inside `controller.js`.
3. **Require the new view for this App**: 
  1. Open `app/app.js`.
  2. Add the URL to the new view inside the array that lists all the other required views.
4. **Add the new view to the injection dependencies list**, so the module will be loaded when the app is bootstrapping: 
  1. Open `app/src/app.module.js`.
  2. Add the new view module name into the list.
5. **Add route** to create a URL inside the App for the new view: 
  1. Open `app/src/app.routes.js`.
  2. Add new state. 
6. **Add new item in Navbar** to link to the new view-page:
  1. Open `app/src/widgets/navbar/module.js`.
  2. Search for `scope.navbarItems` array and list the view inside.
7. Finally, **add a localization text** for the link in navbar:
  1. Open `app/data/locale/en-us.json`.
  2. Add a localization key and value to `widgets/navbar' object.