You can contribute to the `narwhal-processor` by [forking](https://help.github.com/articles/fork-a-repo) the repository and submitting a [pull request](https://help.github.com/articles/using-pull-requests) containing your changes.

**No contribution is too small**

Things you can do include:
* Create a new processor according to the [rules](https://github.com/Canadensys/narwhal-processor/wiki/DesignNote) and include the corresponding unit test
* Review the current processors
* Review the documentation
* Propose new features
* Report issues
* Add dictionaries (see below)

## Add a states or provinces dictionary for your country

1. Make sure to create the `enum` in the [canadensys-core](https://github.com/Canadensys/canadensys-core/wiki/How-to-contribute)  prior to the dictionary.
2. Create a file named `XX_StateProvinceName.txt` in [this folder](https://github.com/Canadensys/narwhal-processor/tree/master/src/main/resources/dictionaries/geography), where `XX` is the [ISO 3166-1 alpha 2](http://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) code of the country.
3. Each line in the file should have the format `NAME\tCODE`. `NAME` is a name variation for the state or province. This could be the official name, the name in another language or a common misspelling. `CODE` is the code that was defined in the `enum` in `canadensys-core`(see point 1).
4. Rules:
   * Use **UPPER CASE** for all content
   * Separate `NAME` and `CODE` with a **tab**.
   * Empty lines are allowed for grouping names
   * Don't use **accents**, as these are ignored during comparison. Letters with accents are replaced by the same letter without accent: `QUÉBEC` -> `QUEBEC`.
   * Don't use **punctuation**, as this is ignored during comparison. Punctuation is removed. This means `PROVINCE D'ANVERS` will become `PROVINCE DANVERS` and `TERRE-NEUVE` will become `TERRENEUVE`. If you want to support both `TERRE-NEUVE` and `TERRE NEUVE`, use 2 lines: `TERRENEUVE` and `TERRE NEUVE`.
5. Send a [pull request](https://help.github.com/articles/using-pull-requests)

Example:
```
QUEBEC	CA-QC
QUEBEK	CA-QC

TERRENEUVE	CA-NL
TERRE NEUVE	CA-NL
```
*Note*: Adding `QUÉBEC	CA-QC` would be useless since this case is already covered by `QUEBEC	CA-QC`.