# Adding A New Page

Each page in the application is being represented by a single view.  
Each view has (at least) one HTML template which contains the structure of the page, and a controller to manage actions and logic on that structure.

All views are located inside the `src` folder under `views`: `app/src/views`.  
For easy maintenance we recommend to separate views in different folders, where each folder has a corresponding name with the view purpose.  
For example, the view that represents the home page will be located under `views/home`.  
For full details about the App structure: [App structure in details](https://github.com/FreeKernelJS/freekerneljs-basic-app/wiki#structure).