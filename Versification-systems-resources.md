There are unfortunately many different versification systems of the Bible. Some of them vary widely from the norm (NAB), others differ only by splitting a single verse into two (ESV vs NIV/KJV). More unfortunate still, there is no definitive source of these different systems available on the web.

For this project I have created a new data file and format to record these versification systems: [transformations.data](https://github.com/curiousdannii/reversify/blob/master/src/transformations.data). As well as being the source from which this project is built, I also hope that it will prove to be a useful human-readable resource for others. As with the rest of the project, it is MIT licensed. This data file borrows the convention of [bible-passage-reference-parser](https://www.npmjs.com/package/bible-passage-reference-parser) of using the ESV as the 'default' translation and versification system from which the others are derived. (For the Apocrypha, the NRSV serves as the default.)

Other resources for versification systems include:

 - [Tyndale STEPBible](https://github.com/tyndale/STEPBible-Data/blob/master/TVTMS%20-%20Tyndale%20Versification%20Traditions%20with%20Methodology%20for%20Standardisation%20for%20Eng%2BHeb%2BLat%2BGrk%2BOthers%20-%20TyndaleHouse.com%20STEPBible.org%20CC%20BY-NC.txt) (mostly source language texts, but explains the reason for each difference)
 - [@openbibleinfo](https://github.com/openbibleinfo)'s [raw translation data](https://gist.github.com/openbibleinfo/6dd946330aa6f86a1897e3f6fd10be52)
   - [his partial spreadsheet of transformations](https://docs.google.com/spreadsheets/d/1z-BPF6Oh68crHp-S_keTiB2_UiY-H-Uotd4E_iPhFAg/edit?usp=sharing)
   - [my JSONification of the full raw data](https://gist.githubusercontent.com/curiousdannii/cac5d7d91b8a305b9dd63bab3aef65f6/raw/1345346540a265f2dc059194379eab3c3668e56a/book-chapter-lengths.json)
 - [BibleOrgSys](https://github.com/openscriptures/BibleOrgSys/tree/master/DataFiles/VersificationSystems)
 - [CCEL](http://www.ccel.org/refsys/refsys.html)
 - [Sword](http://www.crosswire.org/svn/sword-tools/trunk/versification/basicv11ns/)
 - [JSword](https://github.com/crosswire/jsword/tree/master/src/main/resources/org/crosswire/jsword/versification) (sourced, I think, from [STEP](https://www.stepbible.org/))

Please feel free to edit this page to add links to other resources. And if you find mistakes in this project's transformations.data, please [report them](https://github.com/curiousdannii/reversify/issues).