As backend software engineers, we are doing repetitive works
- change models by add/remove/change fields
- update DB
- change API(service, controller, router

What if we can build a set APIs can automatically adapt to these changes?
The concept draws inspiration from both WordPress and Strapi:

From WordPress: It allows changes to entity attributes without altering the code, using hook functions to extend functionalities.
From Strapi: It uses schema definitions to define entities.

There are some concerns about this idea
## Performance
To archive the goal of change database without changing code, 
- I have to use Dictionary<string, object> to represent an Model, boxing values to object add extra costs. 
- The system have to parse schema before do database operations.

So my initial thought is the Universal APIs should be slower than manually using Entity Framework. But my test are surprisingly good, [performance test vs entity framework](https://github.com/fluent-cms/fluent-cms/blob/main/doc%2Fpeformance-tests%2Fperformance-test-fluent-cms-vs-entity-framework.md).  

## How to add business logic
My initial idea is add plug-in, but got advice it's too painful to debug.

I got 3 ideas from community
- add hooks function before and after write database, I have implemented this feature [Hook function demo](https://github.com/fluent-cms/fluent-cms/blob/main/server%2FFluentCMS.App%2FProgram.cs)
- allow inputting regex to verify input, I am going to add this
- support some dynamic language, 

## It's too complicated to do
- With so tools like SqlKata, Dapper, it's not difficult to write query builder
- With Prime React and SWR, it's easy to write the Universal UI. 
- With C# reflection, Dependency Inject, it's easy to add the Hooks, feature.

## Conclusion
With focus and efforts, I am glad finally turn the idea to a workable software.
