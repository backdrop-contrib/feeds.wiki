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

## 1) Implement target alter hook

First the presence of an additional mapping target needs to be declared to Feeds. This is done by implementing an alter hook that modifies the array of available mapping targets. Additional mapping targets must have a name, a description and a callback. Name and description are used on the mapping form of a processor, the callback is invoked if a site builder has added the mapping target to a processor configuration and a feed item is presently being imported.

There are different target alter hooks for node and term processors; they are documented in `feeds.api.php`. This guide focuses on extending the node processor.

```
/**
 * Implements hook_feeds_processor_targets_alter().
 */
function mymodule_feeds_processor_targets_alter(&$targets, $type, $bundle) {
  if ($type == 'node' && $bundle == 'my_content_type') {
    $targets['my_target_field'] = array(
      'name' => t('My Target Field'),
      'description' => t('Shows up in legend on mapping form.'),
      'callback' => 'mymodule_set_target', // See 2)
    );
  }
}
```

## 2) Implement callback

Now all that is left is to implement the callback.

```
/**
 * Mapping callback.
 */
function mymodule_set_target($source, $entity, $target, $value, $mapping) {
  $entity->{$target}[$entity->language][0]['value'] = $value;
  if (isset($source->importer->processor->config['input_format'])) {
    $entity->{$target}[$entity->language][0]['format'] =
      $source->importer->processor->config['input_format'];
  }
}
```

## Frequently asked questions on Mapping

_Where can I learn more than what's documented here?_

For further information, look at code. A good place to start reading is `mappers/content.inc` or for a more advanced example, `mappers/filefield.inc`. For learning more about the internal gears of mapping in Feeds, refer to the [Doxygen documentation's](http://labs.treehouseagency.com/feeds-docs/) module section.

_Should I submit my mapper as a patch to Feeds?_

Generally speaking, the most preferable location for a mapper integration is the module that is home to the mapping target.

If this is not possible (e. g. for core modules like taxonomy) a mapper can be implemented as a patch to Feeds. Another reason why a mapper would be included with Feeds is that the integrated module is very popular (e.g. Filefield, Date modules).

For easing maintenance, mappers that are included in Feeds must have tests verifying their functionality.

`I can't find a mapper for targets like the node title`

Simple mapping targets on the subject of the processor - for example the node title or the node body field in `FeedsNodeProcessor` - are implemented natively in the `getMappingTargets()` and `setTargetElement()` methods of the processors themselves. These appear in the Feeds UI under Mapping. For example:

* `FeedsNodeProcessor.inc`: Defines the Base Node Fields, such as Node ID, User ID, User Name, User Mail, Published Status, etc.
* `FeedsEntityProcessor.inc`: Custom Entities get the targets fields using the properties defined at the `hook_entity_property_info()`. For Feeds to read the properties it is necessary to define the setter callback to `entity_property_verbatim_set`:

```
$properties['content_type'] = array(
    'label' => t("Content Type"),
    'type' => 'text',
    'description' => t("Content Type."),
    'schema field' => 'content_type',
    'setter callback' => 'entity_property_verbatim_set',//for Feeds Mapping. Won't show otherwise!
  );
```

# Programmatic operations

## Create a feed node programmatically

This example demonstrates how to create a [Feed node](http://drupal.org/node/622710) programmatically. It assumes that there is an [Importer](http://drupal.org/node/622710) configured and attached to the content type 'feed'. The Importer uses an HTTP fetcher.

```
$node = entity_create('node', array(
  'type' => 'feed',
  'title' => 'My feed',
));
$node->feeds['FeedsHTTPFetcher']['source'] = 'http://example.com/rss.xml';
$node->save();
```

## Auto node title

If you want automatic node title from the feed URL, you can use this snippet below.

```
feeds_include_library('common_syndication_parser.inc', 'common_syndication_parser');
feeds_include_library('http_request.inc', 'http_request');

$node = entity_create('node', array(
  'type' => 'feed',
  'title' => '',
));

$feed = http_request_get($url);
if (!empty($feed->data)) {
  $feed = common_syndication_parser_parse($feed->data);
  if (!empty($feed['title'])) {
    $node->title = $feed['title'];
  }
$node->feeds['FeedsHTTPFetcher']['source'] = 'http://example.com/rss.xml'; 
$node->save();
```

## Trigger import programmatically

This example shows how to import a feed programmatically. It can be read in continuation of the previous example.

```
// Using Batch API (user will see a progress bar).
feeds_batch_set(t('Importing'), 'import', 'my_importer_id', $node->nid);
// Not using Batch API (complete import within current page load)
while (FEEDS_BATCH_COMPLETE != feeds_source('my_importer_id', $node->nid)->import());
```

Note: To do this with a stand alone feeds importer (that is, if the importer form is not a node), you set the `$node->nid` to zero.

