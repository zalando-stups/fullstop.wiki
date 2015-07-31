### Building Fullstop

We use Maven as the Build-Tool. It's there for a long time and we don't do any fancy stuff. So, a simple
`mvn install` should be enough to build the entire project from the checkout directory.

### But ...

... we have structured the project in a way that it is possible to modules to be developed in it's own lifecycle and group them some way.

#### fullstop-parent-poms
[source](https://github.com/zalando-stups/fullstop/tree/master/fullstop-parent-poms)

Parent-poms used by plugins or non-plugin modules can be found here. Most configuration for release and build of modules is defined in these parent-poms.

#### fullstop-apis
[source](https://github.com/zalando-stups/fullstop/tree/master/fullstop-apis)

We put every api-module (fullstop-plugin-api, fullstop-violation-api) into the 'fulstop-apis'-folder. We hope that these modules do not change so often ;-)

#### fullstop-core
[source](https://github.com/zalando-stups/fullstop/tree/master/fullstop-core)

Is a maven multi-module-project with components absolutely necessary to run a fullstop-application.

#### fullstop-aws-support
[source](https://github.com/zalando-stups/fullstop/tree/master/fullstop-aws-support)

Contains some distinct tiny modules with services needed by most of the plugins that we build for our usecases. Maybe these modules are interesting for others too.

Every module has it's own lifecycle and can/should be released independently.

#### fullstop-plugins
[source](https://github.com/zalando-stups/fullstop/tree/master/fullstop-plugins)

All plugins for our needs can be found here. At current time this is multi-module-project but this will change in the near future. Plugins will then also have it own lifecycle.

#### fullstop-violation
[source](https://github.com/zalando-stups/fullstop/tree/master/fullstop-violation)

Modules that can handle 'Violation's can be found here. Maybe you want to persist violations in DB.

But you are free to handle that in your own way.

#### fullstop-web
[source](https://github.com/zalando-stups/fullstop/tree/master/fullstop-web)

Controllers to handle requests (api, re-processing of events, ..) can be found here. This is currently work in progress and has to be splitted into more modules to give users more choices.

#### fullstop-testing
[source](https://github.com/zalando-stups/fullstop/tree/master/fullstop-testing)

Support for testing plugins is implemented in these modules. There are also some samples on how to run 'fullstop' locally without processing any events from aws to make sure that at least a startup is possible (quick dependency test). ;-)


