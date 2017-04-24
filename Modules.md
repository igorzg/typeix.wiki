Each application is set of various modules and each application requires at least root module.

![](http://www.igorivanovic.info/media/typeix_modules.png)

Each module is set of:
* Controllers
* Routes which navigates to controllers
* Services / components / models
* Views (you can choose any templating engine)
* Imported modules

Use **@Module( IModuleMetadata )** decorator to declare a module.

```ts
interface IModuleMetadata {
   imports?: Array<Function | IProvider>;
   exports?: Array<Function | IProvider>;
   name?: string;
   controllers: Array<IProvider | Function>;
   providers?: Array<IProvider | Function>;
}
```

* **Imports:** contains list of modules to import (nested modules).
* **Exports:** list of services from current module to be exported.
* **Name:** root module does not require name all others must have provided name.
* **Controllers:** list of controllers which are bounded to this module.
* **Providers:** list of services / components / singletons

Declaring a root or application module **application.ts** and root module requires **Logger** and **Router** providers to be provided and those services are built-in framework.

```ts
import {Module, Logger, Inject, IAfterConstruct, Router, Methods, LogLevels} from "typeix";
import {Assets} from "./components/assets";
import {HomeController} from "./controllers/home";
import {TemplateEngine} from "./components/mu2";
/**
 * Application entry point
 * @constructor
 * @function
 * @name Application
 *
 * @description
 * \@Module is used to define application entry point class
 */
@Module({
  controllers: [HomeController], // controllers attached to this module
  providers: [Logger, Router, Assets, TemplateEngine] // services attached to this module
})
export class Application implements IAfterConstruct {

  @Inject(Logger)
  logger: Logger;

  @Inject(Router)
  router: Router;

  /**
   * @function
   * @name Application#afterConstruct
   *
   * @description
   * After construct use injected values to define some behavior at entry point
   * Defining main route, all routes are processed
   */
  afterConstruct() {

    this.logger.enable();
    this.logger.printToConsole();
    this.logger.setDebugLevel(LogLevels.BENCHMARK);

    this.router.addRules([
      {
        methods: [Methods.GET],
        route: "home/favicon",
        url: "/favicon.ico"
      },
      {
        methods: [Methods.GET],
        route: "home/index",
        url: "/"
      }
    ]);

  }
}

```