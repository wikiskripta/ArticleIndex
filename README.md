# ArticleIndex

Mediawiki extension.

## Description

* Version 1.0
* Extension displays index of words in an article.
* Adding tag <aindex display="">indexed_word</aindex>.
    * _display_ is optional. Displays text in attribute instead of indexed word in the list bellow.
* Words in these tags are displayed in place of tag <articleindex/> in alphabet order grouped by first letters. 
* Clicking the word highlights his tagged occurences and moves page to the first occurance of the word.


## Installation

* Make sure you have MediaWiki 1.25+ installed.
* Download and place the extension's folder to your /extensions/ folder.
* Add the following code to your LocalSettings.php: `wfLoadExtension( 'ArticleIndex' )`;


## Internationalization
This extension is available in English and Czech language. For other languages, just edit files in /i18n/ folder.


## Authors and license

* [Josef Martiňák](https://bitbucket.org/josmart/)
* MIT License, Copyright (c) 2017 First Faculty of Medicine, Charles University
