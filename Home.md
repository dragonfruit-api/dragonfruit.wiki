**TL;DR:** Dragonfruit is a tool which creates APIs from real data.  It allows designers, developers, and data modelers to collaborate better and to quickly iterate APIs, applications, and data models. 

# Quick Start
Go to the [Dragonfruit Starter](https://github.com/ideo/dragonfruit-starter) repository and follow the instructions there. 

# What Dragonfruit Does
Dragonfruit introspects your sample data, translates it into an API specification, and then serves APIs based on that specification.  This allows you to quickly build, test and tweak APIs and data models.  

Dragonfruit uses the [Swagger](https://swagger.io/) API specification format, and so plays nicely with the larger Swagger tooling ecosystem.  

# Installing and using Dragonfruit from the command line
To install Dragonfruit on Macs use Homebrew: `brew install dragonfruit`.  For other systems or check out the instructions to [build from source](https://github.com/ideo/dragonfruit-cli).

For more information on running Dragonfruit, check out the documentation at [Dragonfruit CLI](https://github.com/ideo/dragonfruit-cli).

# Detailed Documentation
* [How Dragonfruit builds API endpoints](https://github.com/ideo/dragonfruit/wiki/1.-Endpoints-and-Operations)
* [How Dragonfruit parses your data into models and queries](https://github.com/ideo/dragonfruit/wiki/2.-Models-and-Queries)
* Best practices for structuring your sample data
* Other tips and common questions


# Contributing
We welcome contributions.  Your code is awesome. 

Please read [Dragonfruit's application architecture] to get a sense of the different components within the codebase.  

Some things we'd love to have:

* Support for more database back-ends
* Support and validation for more string formats
* More examples and quick starts
* Better installation and distribution on non-Macintosh systems

Please send contributions as a pull request, make sure your changes compile and are formatted with [Gofmt](https://golang.org/cmd/gofmt/), and ensure that all changes pass tests defined in [Dragonfruit Testing](https://github.com/ideo/dragonfruit-testing). 

# Where is everything in the project?
The Dragonfruit project contains several repositories:
* [Dragonfruit Core](https://github.com/ideo/dragonfruit) - the internal libraries for Dragonfruit (mainly for people who want to develop new functionality)
* [Dragonfruit CLI](https://github.com/ideo/dragonfruit-cli) - the command line interface for Dragonfruit
* [Dragonfruit Starter](https://github.com/ideo/dragonfruit-starter) - a quickstart example project
* [Dragonfruit Testing](https://github.com/ideo/dragonfruit-testing) - integration tests for Dragonfruit

