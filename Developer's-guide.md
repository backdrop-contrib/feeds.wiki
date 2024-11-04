This section gives an introduction to Feeds' APIs and explains how to use them to address more complex use cases with Feeds.

This is for you if you are considering to write code that hooks into Feeds or if you are trying to fix a problem in Feeds and you need to get a quick overview of its architectural concepts.

The developer's guide builds on top of the site builder's guide to Feeds. If you are completely new to Feeds, start with the site builder's guide.

# Architecture

Feeds consists of three modules:

* Feeds module (feeds.module) contains entry points to the Feeds API (feeds.api.php) and the production UI (feeds_ui/feeds_ui.module) (e. g. import forms).
* Feeds Admin UI (feeds_ui/feeds_ui.module) module contains the UI elements necessary for configuring and managing Feeds during a site build. It can be optionally shut off once a site is built out (to not much security or performance gain, however).
* Feeds Defaults (feeds_import/feeds_import.module via feeds_import/feeds_import.feeds_importer_default.inc) contains a couple of default importer configurations for getting started with feeds.

The feeds module itself provides the most important hook implementations, plugin functions and wrapper functions for retrieving objects of Feeds' API classes.

The most important API classes are:

* class `FeedsImporter`: contains a `FeedsFetcher`, a `FeedsParser` and a `FeedsProcessor` plugin object and the configuration of the importer and its plugins.
* abstract class `FeedsPlugin`: base class for all plugins
* abstract class `FeedsFetcher`, abstract class `FeedsParser`, abstract class `FeedsProcessor`: Base classes for the three possible types of plugins. Derived from `FeedsPlugin` class.
* class `FeedsSource`: holds a source (i. e. a URL or a file path). A `FeedsSource` object is being passed into `FeedsImporter` when importing from that source. A `FeedsSource` can be tied to a specific node or not.
* abstract class `FeedsConfigurable`: base class for configurable and persistent entities (`FeedsImporter`, `FeedsPlugin` and `FeedsSource`)
* class `FeedsScheduler`: this class is responsible for periodic import (= aggregation).

# Plugins API

Feeds has a plugin API that works similar to Views. Examples can be found in Feeds own `feeds.plugins.inc`.

SUMMARY: A module that wants to provide its own Fetcher, Parser or Processor plugin must declare a plugin and implement it.

## Declaration of a Feeds plugin

Implement `hook_feeds_plugins()` and return an array of plugin definitions.

A plugin definition must contain a name, a description and a handler. The handler must contain a parent plugin name, the class name of the plugin, the file and path identifying the location of the definition of the plugin. Feeds distinguishes between the key of the plugin definition (the key of the plugin in the `$info` array) and the class name of the plugin handler. However, most of the times the class name and the key are the same.

Every plugin must be derived either directly or indirectly from either `FeedsFetcher`, `FeedsParser` or `FeedsProcessor`. The value of the parent property refers to the plugin key of another plugin, not its class name.

Example

In file `mymodule.module`: 

```
/**
 * Implements hook_feeds_plugins().
 */
function mymodule_feeds_plugins() {
  $info = array();
  $info['MyParser'] = array(
    'name' => 'My parser',
    'description' => 'Parses custom data.',
    'handler' => array(
      'parent' => 'FeedsParser', // A plugin needs to derive either directly or indirectly from FeedsFetcher, FeedsParser or FeedsProcessor.
      'class' => 'MyParser',
      'file' => 'MyParser.inc',
      'path' => backdrop_get_path('module', 'mymodule'),
    ),
  );
  return $info; 
}
```

in file mymodule.install:

```
function mymodule_enable() {
  //clear the cache to display in Feeds as available plugin.
  cache_clear_all('plugins:feeds:plugins', 'cache');
}
```

Note: If you intend to extend the `SimplePie` parser, as described below, you will need to declare your plugin handler as follows: `'parent' => 'FeedsSimplePieParser'` or else you will receive an error message about a missing class when you try to enable your parser.

## Implementation of a Feeds plugin

The implementation of the plugin needs to reside in the file indicated in `hook_feeds_plugins()`. When the plugin is requested (for instance when Feeds displays a list of available plugins to the user, or when a plugin is loaded to import a source), it is dynamically loaded from this file.

Depending on which plugin type (Fetcher, Parser or Processor) is implemented, a varying set of methods must or can be defined or overwritten. The classes used to implement Fetcher, Parser and Processor plugins do the main part of their work through methods named fetch(), parse() and process() respectively. For details, refer to `FeedsFetcher`, `FeedsParser` or `FeedsProcessor` class.

# Mapping API

Feeds allows other modules to define additional mapping targets by way of alter hooks. The API hooks are specific to the processor in use but they work very similar. An API implementer adds additional mapping targets via the alter hook. These targets contain a name, a description and a callback. The callback will be invoked by Feeds if a user has picked the mapping target for their importer.

Here is a step by step guide showing how to implement a new mapping target.

## ) Implement target alter hook

First the presence of an additional mapping target needs to be declared to Feeds. This is done by implementing an alter hook that modifies the array of available mapping targets. Additional mapping targets must have a name, a description and a callback. Name and description are used on the mapping form of a processor, the callback is invoked if a site builder has added the mapping target to a processor configuration and a feed item is presently being imported.

There are different target alter hooks for node and term processors; they are documented in `feeds.api.php`. This guide focuses on extending the node processor.

