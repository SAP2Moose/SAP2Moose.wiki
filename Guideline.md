# Documentation
The application should be self documented as far as possible.

Use *ABAP Doc* comments to explain the intention of classes, methods and sttributes. Assume that every developer uses *Eclipse* for development or will look for this comments. If SE80 is used, add *ABAP Doc* comments in the source based view. Be carefull when adding names to classes, methods or attributes that they do not contratict the *ABAP Doc* comments.

Do not write the same topic twice, use references instead. *Duplicate documentation* is nearto as problematic as *duplicate code*.

Assume interuption. Describe all plans and intentions in the Wiki or in the code. Delete obsolete documentation if required.

Keep all texts correct and as short as possible. Computers can interprete lengthy, badly written code, humans fail if they face documentations like this.

# Main Architecture
## Principles
1. No *functionality* without *requirement*.
2. No *functionality* without a *unit test* that will break if the *functionality* is removed
3. Keep *unit tests* as simple as possible, there is no need to test features twice
4. Add and adapt *integration tests* if required. These are currently unit tests that call many method and test complex situations
5. Errors should be found in an *unit test* and not in an *integration test* to make bug fixing easier.
6. *No source code is exported to a file*. It would be possible with FAMIX, but it will not be done to prevent that coding will accidentally shared by sharing the mse files.
7. This is not a customer application. No conventions that are common in typical customer applications have to be used. The developers are free to choose a coding style that fits best here (Or even follow strictly the rules they are used to).
8. Feel free to experiment. This is an open source project and an ideal platform to do this :-).
9. Actual security guidelines are to be applied (but are not yet specified here). *The coding must not add security problems to a system*. It must not threaten the stability of a system. Assume that it will run in productive development systems.

## SAP Releases and IT Infrastructure
### Releases
Unit Tests are developed for an ABAP 7.50 system so that new statements as TEST-SEAM and the constructore operators are working.

Use only ABAP statements that are available on *NW AS ABAP 7.50 SP02*. Such a system is available by SAP for local [Installation](https://blogs.sap.com/2016/11/03/sap-nw-as-abap-750-sp02-developer-edition-to-download).

In Unit Tests all new ABAP statements that are available for ABAP 7.50 can and shall be used.

The application shall run on a ABAP 7.02 system. Use only old ABAP statements to acchieve this. The only exception are the statements TEST-SEAM and END-TEST-SEAM. These are automatically removed when the extraction program is generated.
### abapGit
Use *abapGit* to synchronize the global programming objects with your SAP System.

You may edit the *abapGit* files with coding using a text editor if required.
### Generate program for extraction
The application is developed with global classes. This is required to use *unit tests*.
The program `Z2MSE_TRANSLATE_TO_LOCAL` is used to generate a simple program that is compatible to old releases. This is the extraction program that has to be implemented on the target system. Texts are provided currently in the file `z_moose_extractor_tests.txt` and can be added if required.

There are currently (March 2017) two templates. The templates are working programs that use the global classes. They have comments that are interpreted by `Z2MSE_TRANSLATE_TO_LOCAL` to generate the extraction reports. If classes are new or dependencies change, this comments have to be adapted.

`Z2MSE_MOOSE_EXTRACTOR2` is the new template for version 2. Uses the global classes when executed during development.

`Z2MSE_MOOSE_EXTRACTOR` is the template for the first version of the extractor.
### Package structure
`Z2MSE` is the top package. All elements in this package are synchronized to the git repository.

`Z2MSE_MAIN` contains all packages with the core logic. 
Execute Unit Tests with coverage on this package to get the actual test coveragge. Subpackages:

- `Z2MSE_EXTRACT` contains classes to extract information from SAP
- `Z2MSE_FAMIX` contains classes that implement the FAMIX model
- `Z2MSE_MSE` contains classes to handle the mse file

`Z2MSE_TEMPLATE` contains the programs with the template. 
Run this program during tests. 
Use this program to generate a single report that can run stand-alone on another system.

`Z2MSE_TEST` contains a reference application that is used for integration tests. 
If changes are made in this class, *unit tests* that behave as integration test will likely fail and have to be adapted.
Top packages:

- `Z2MSE_TEST_INITIAL_SELECTION` This package is selected in integration tests
- `Z2MSE_TEST_NO_INITIAL_SELECTN` Contains elements that are not selected initially but will be selected due to the where-used-analysis.

`Z2MSE_OBSOLETE` contains logic that is or *that is planned to become* obsolete. 


`Z2MSE_SAP` contains SAP specific classes that are currently replaced by classes in package `Z2MSE_FAMIX`. It may become obsolete in the future. The current impression is, that it increases complexity without sufficient benefit.


### Spin offs

#### Release translator
`Z2MSE_RELEASE_TRANSLATOR` was used to replace new ABAP statements with older ones. Currently not used.

## Unit tests
Use *unit tests* to achieve the above mentioned principles. The test coverage should be high but not 100%.

Use TEST-SEAM statements if it is the best way to write a good test. Use test classes or parameters in normal classes if this appears to be better.

## Requirements

Formal [*requirements*](../wiki/Requirements) are used to keep track of this applications.

Add the ID of an *requirement* at the part of the code where it is fullfilled. This can be in the *code*, in the *unit test* or in both.

## Coding style
The main means to achieve quality is a good test coverage. All other techniques can be used if they help or ommited if they add too much complexity or reduce readability.

Names for variables and methods should be easy to read. Prefixes can be used or ommited. There are often arguments to use g_ for global variables. Parameters have typically no prefix, unless it appears to help if they have.


