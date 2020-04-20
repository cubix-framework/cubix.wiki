## Upgrading dependent language packages

Process for upgrading a language package for some target language:

1. Check if the package has been updated in the meantime and is included in the latest Stackage.

2. For most packages, we only depend on its AST definition, parser, and pretty-printer. Typically, we can assume the parser will be mostly correct (though we still must run regression tests), but the pretty-printer's tend not to be tested. However, we will only get compile errors if the AST definition changes.

3. If there have been changes in the target language reflected with changes in the AST, then choose between the following two options:

* Update the Cubix language definition immediately to the new version of the language. Test all transformations.

* Fork an old version of the package, update it to latest GHC, switch dependence to this version, and create a ticket in BACKLOG to later upgrade support of this language. If you pick this option, then the upgrade is done; ignore remaining steps.

4. If we have forked the package, then re-apply our changes to the new version, and depending on helpfulness/responsiveness of maintainer, attempt to get merged.

5. If we succeeded on getting a language package change merged,  then, on the next Stackage upgrade, remove the dependency on the custom version of the package.

**Exceptions**


* For Java, we use an (old, as of 4/20/20) version of http://javaparser.org/ , with language-java's parser as a fallback (as it contains numerous parser bugs), using https://github.com/jkoppel/javaparser-to-hs . If there are AST changes, javaparser-to-hs bridge will need to be updated. Long-term, one option is to generate a Haskell AST from javaparser and drop dependence on language-java, though we will still need a pretty-printer.

* For language-javascript, its pretty-printer is useless without maintaining a lot of annotations about locations in the original source code. We have written our own pretty-printer to use instead. It may need to be updated.