You can contribute to the narwhal-processor in different ways:

Using a [Pull Request](https://help.github.com/articles/using-pull-requests)
* Create a new processor according to the [rules](https://github.com/Canadensys/narwhal-processor/wiki/DesignNote) and including the corresponding unit test.
* Review current processors

## Add dictionary for the states or provinces of your country
* Make sure to create the `enum` in the [canadensys-core](https://github.com/Canadensys/canadensys-core/wiki/HowToContribute)  prior to the dictionary.
* Create a file named XX_StateProvinceName.txt where XX is the [ISO 3166-1 alpha 2](http://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) of the country. This file shall be in the folder https://github.com/Canadensys/narwhal-processor/tree/master/src/main/resources/dictionaries/geography.