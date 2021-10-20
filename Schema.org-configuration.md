| :bell: | This is a quick write-up of the ways the SEO component is determining what information to add to the schema-org-markup. Its work in progress. Feel free to add your thoughts in [Discussions](https://github.com/dnb-org/components/discussions) and open [Issues](https://github.com/dnb-org/components/issues) or PRs. |
| --- | :--- | 
| :warning: | **ALL** samples in this document assume you have a file `config/_default/params.toml`. If you add the setup to your `config.toml` in the root directory then add `[params]` to the subsections. Also, I will only document TOML setup options. You either know how to transform that to YAML or JSON configurations or use a converter that does the trick.  |

# Manual Setup

All schemas can **explicitly** be set up by adding their values in dictionaries/arrays in the params configuration section. 

```toml
[schema-org]
[schema-org.thing]
title = "value"
```

The currently implemented `Things` are:

- Thing > CreativeWork > [_WebSite_](https://schema.org/WebSite)

Things can be CamelCased or lowercased. The component will catch it.

The above will override the places that the default setup will look at for this information. Elements that can have only one object need to be added via `[schema-org/objectname]` and elements that allow multiple items need `[[schema-org/objectname]]`.

The schema setup is "forgiving", meaning, that there are several ways for the layouts to retrieve the information to display and if the information is not available it will ignore the value graciously.

# Debugging and Logging

This component uses the dnb-org logging component and depending on the threshold will log the following information into the log:

| log level | amount of info |
| --- | :--- |
| 9 | note what config (or default) is retrieved for what schema item, noting all missing items, extensive info about possible additions |
| 5 | noting all missing items |
| 3 | silence and only errors on required items |

# Global Setup

Global setup will result in identical schema markup over all documents of the website. This is useful for website and author information. The following settings are retrieved:

- to be written...

# Specific Setups

- to be written...

