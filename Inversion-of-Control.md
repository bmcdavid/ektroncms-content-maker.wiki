# WSOL IoC Container
## Setup

Install package via nuget. The package name is WSOL.IocContainer. The functionality under the hood uses DryIoc.

## Register Dependencies

To register any custom mappings, create a class that implements **IConfigureContainer** which has a method to configure the DryIoc container. 

**Tip:** Advanced techniques can be found at the [project's wiki](https://bitbucket.org/dadhi/dryioc/wiki/Home).

**Tip:** Add a using statement for DryIoc to expose useful register statements.
Example mapping class:

```
public class CustomMapping: IConfigureContainer
 {
        public void ConfigureContainer(IRegistry registry)
        {
            registry.Register<IInterface, ConcreteClass>(); // simplest, creates transients or new objects for each time its resolved.

            registry.Register<IInterface, ConcreteClass>(Reuse.Singleton); // singleton instance

            // Example of Service object with constructor requiring IInterface parameter
            registry.RegisterDelegate<IService>(r => new Service(Locator.Get<IInterface>()));
        }
}
```

### Using Registered Dependencies
The package contains a Locator class which resolves types to their mapping.

```
var IService server = WSOL.IocContainer.InitializationContext.Locator.Get<IService>(); 
// will return a new Service() object.
```