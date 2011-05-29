##Introduction

In the version 1.5 the SQL Processor has a new ANTLR grammar defined in `SqlProcessor.g`. This grammar is common for all the SQL Processor artifacts and is fully backward compatible. It's the first step towards the accompanying grammar based on Xtext, which is dedicated to the coming Eclipse plugin. The primary goal is enable smart SQL Processor artifacts creation and editing. <br>All these artifacts are persisted in any file and can be loaded with the new SQL Processor engine loader `SqlProcessorLoader`. Still all the artifacts can be persisted in the property file and can be loaded using the original lader `SqlEngineLoader`.

##The new grammar 

TODO

##The new loader 

TODO