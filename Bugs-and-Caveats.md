**Specifications and tools from [rml.io](https://rml.io/)**

[RML](https://rml.io/specs/rml/), [YARRRML](https://rml.io/yarrrml/), and [`yarrrml-parser`](https://github.com/RMLio/yarrrml-parser/)
* Mapping deeper structures cannot be done with [RDF containers](https://www.w3.org/TR/rdf-schema/#ch_containervocab) since they are not supported (yet). One solution is to create different mappings for the different levels of the data structure, and then linking them. However, this approach has been causing [memory issues in RocketRML](https://github.com/hestiaAI/hestia-rml-demo/issues/20). Relevant issues in `yarrrml-parser`: [issue 1](https://github.com/RMLio/yarrrml-parser/issues/67), [issue 2](https://github.com/RMLio/yarrrml-parser/issues/100), [issue 3](https://github.com/RMLio/yarrrml-parser/issues/111#issuecomment-806839245)
* [Be careful when declaring sources and targets with shorthand notation](https://github.com/RMLio/yarrrml-parser/issues/126)
* [`yarrrml-parser` uses advanced ES syntax](https://github.com/semantifyit/RocketRML/issues/20#issuecomment-880192637) so Babel needs to be configured to [transpile the required code](https://github.com/hestiaAI/hestia-rml-demo/blob/edbe749758c9c5701c19befc02eaa4743aa7fe61/nuxt.config.js#L114-L116)

**Other tools**

[`RocketRML`](https://github.com/semantifyit/RocketRML)
* [RocketRML is a Node.js library, but I was able to get it working as a client library by proper webpack configuration](https://github.com/semantifyit/RocketRML/issues/20#issuecomment-880192637) 
* [Targets are not supported](https://github.com/semantifyit/RocketRML/issues/22)
* [Memory issues](https://github.com/hestiaAI/hestia-rml-demo/issues/20)
* [Mapping nested structure directly does not work in RocketRML](https://github.com/hestiaAI/hestia-rml-demo/issues/46)