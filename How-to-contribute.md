You can contribute to the `narwhal-processor` by [forking](https://help.github.com/articles/fork-a-repo) the repository and submitting a [pull request](https://help.github.com/articles/using-pull-requests) containing your changes.

Things you could do include:
* Create a new processor according to the [rules](https://github.com/Canadensys/narwhal-processor/wiki/DesignNote) and include the corresponding unit test
* Review the current processors
* Add dictionaries (see below)

## Add dictionary for the states or provinces of your country
* Make sure to create the `enum` in the [canadensys-core](https://github.com/Canadensys/canadensys-core/wiki/How-to-contribute)  prior to the dictionary.
* Create a file named XX_StateProvinceName.txt where XX is the [ISO 3166-1 alpha 2](http://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) of the country. This file shall reside in the folder https://github.com/Canadensys/narwhal-processor/tree/master/src/main/resources/dictionaries/geography.
* The structure of the content of the file is simply `NAME	CODE`. `NAME` is a way to write the state or province. This could be in another language or could be a common misspelling. `CODE` is the 2 letters code that was defined in the [canadensys-core](https://github.com/Canadensys/canadensys-core/wiki/How-to-contribute).
* The file content must be all upper case
* All accents and punctuation will not be considered for comparison. Letters with accents will be replaced by the same letter without accent and punctuation will be removed. Meaning that the dictionary file should not contain any letter with accent. Be careful with the punctuation rule : `PROVINCE D'ANVERS` will become `PROVINCE DANVERS` but `TERRE-NEUVE` will become `TERRENEUVE`. If you want to support the 2 words separately, you will need to add `TERRE NEUVE` on the next line.
* The `NAME` and `CODE` are separated by a tab.
* Example:
```
QUEBEC	QC
QUEBEK	QC
TERRE-NEUVE	NL
TERRE NEUVE	NL
```
Adding `QUÉBEC	QC` would be useless since this case is already covered by `QUEBEC	QC`