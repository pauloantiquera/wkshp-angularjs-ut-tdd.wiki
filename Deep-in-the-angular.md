We are almost ready to start, but wait. There something we need to know about AngularJS.

It's a SPA framework which provides: 
* Modularity
* Two way binding
* Logic addition to the view
* Dependency injection (reusable and testable)

**Modules -** are containers for different parts of angular application. Their flexibility and resources allow creating well organized apps, by the other hand, we can easily get lost and do a great mess. Strong concepts and best practices are always needed. Special thanks to John Papa for his style guide <https://github.com/johnpapa/angular-styleguide>. Some module elements are config, run, constant and value blocks. The most important recipes provided by modules we gonna see in details in the following.

**Controllers -** they provide a elegant way to add logic/behavior to the presentation. Furthermore they permit a separation among model view and handling. Scopes are powerful tools, so let's use them to solve real deals, they are much more than only models for view.

**Services/Factories -** they help us to stay "DRY". That's it DO NOT REPEAT YOURSELF. Services and factories are manners to share code. Please, don't ask me   how to inject a controller into another.

**Directives - ** are ways to reuse layout stuff, also permit to put some behavior to pieces of layout.

**Http Interceptors -** allow inject some actions before and after http requests/responses.

All these are well describe in AngularJS documentation <https://docs.angularjs.org/guide>.