### Building Fullstop

We use Maven as the Build-Tool. It's there for a long time and we don't do any fancy stuff. So, a simple
`mvn install` should be enough to build the entire project from the checkout directory.

### But ...

... we have structured the project in a way that it is possible to modules to be developed in it's own lifecycle.