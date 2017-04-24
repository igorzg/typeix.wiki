**@Controller** is instantiated and destroyed on each request.

```ts
export interface IControllerMetadata {
 name: string;
 filters?: Array<TFilter>;
 providers?: Array<IProvider|Function>;
}
```

Each service which is added in to providers at **@Controller** is instantiated on each request as well, controllers support inheritance and actions are inherited as well.

### Controller decorators:
* @Action(name) 
* @Before(actionName)
* @After(actionName) 
* @BeforeEach
* @AfterEach 
* @Param 
* @Chain 
* @Produces 
* @Inject

Controller supports action chains on each chain you can stop chain propagation.

### Action decorators:
* @BeforeEach - we trigger before each action
* @Before(name) - we trigger before action
* @Action(name) - we provide action name defined by router 
* @After(name) - we trigger after action
* @AfterEach - we trigger after each action

### Action parameter decorators:
* @Chain - contains chained data
* @Param(name) - is used in actions itself to get data from path defined by router

### Dependency injection decorators:
* @Inject(name) - provide injection by token / string


### Home controller 
```ts
/**
 * Controller example
 * @constructor
 * @function
 * @name HomeController
 *
 * @description
 * Define controller, assign action and inject your services.
 * Each request create new instance of controller, your Injected type is injected by top level injector if is not defined
 * as local instance as providers to this controllers.
 *
 * Controllers can be Inherited by thy don't necessary need's to be inherited
 */
@Controller({
  name: "home"
})
export class HomeController {

  @Inject(Assets) assetLoader: Assets;
  
  @Inject(Request) request: Request;

  @Inject(Router) router: Router;
 
  @Inject(TemplateEngine) engine: TemplateEngine;

   /**
   * @function
   * @name fileLoadAction
   *
   * @description
   * This action loads file from disk
   * \@Produces("image/x-icon") -> content type header
   */
  @Produces("image/x-icon")
  @Action("favicon")
  faviconLoader(): Promise<Buffer> {
    return this.assetLoader.fileLoadAction("favicon.ico");
  }

   /**
   * @function
   * @name beforeIndex
   *
   * @description
   * Index action chain
   */
  @Action("index")
  myActionIndex(@Chain data: string): Promise<string> {
    return this.engine.compileAndRender("home", {
      data,
      id: "NO_ID",
      name: "this is home page",
      title: "Home page example"
    });
  }


}
```