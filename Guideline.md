# Documentation
The application should be self documented as far as possible.

Use *ABAP Doc* comments to explain the intention of classes, methods and sttributes. Assume that every developer uses *Eclipse* for development and is able to see this comments. If SE80 is used, add *ABAP Doc* comments in the source based view.

Do not say the same thing twice, use references instead. *Duplicate documentation* is nearto as problematic as *duplicate code*.

Assume interuption. Describe all plans and intentions in the Wiki or in the code. Delete obsolete documentation if required.

Keep all texts correct and as short as possible. 

# Main Architecture
## Principles
1. No *functionality* without *requirement*.
2. No *functionality* without a *unit test* that will break if the *functionality* is removed
3. Keep *unit tests* as simple as possible, there is no need to test features twice
4. Add and adapt *integration tests* if required. These are currently unit tests that call many method and test complex situations
5. Errors should be found in a *unit test* and not in an *integration test* to make bug fixing easier.
6. Feel free to experiment. This is an open source project and an ideal platform to do this :-).

## SAP Releases
Unit Tests are developed for an ABAP 7.50 system so that new statements as TEST-SEAM and the constructore operators are working.

Use only ABAP statements that are available on *NW AS ABAP 7.50 SP02#. Such a system is available by SAP for local [Installation](https://blogs.sap.com/2016/11/03/sap-nw-as-abap-750-sp02-developer-edition-to-download).

In Unit Tests all new ABAP statements that are available for ABAP 7.50 can and shall be used.

The application shall run on a ABAP 7.02 system. Use only old ABAP statements to acchieve this. The only exception are the statements TEST-SEAM and END-TEST-SEAM. These are automatically removed when the extraction program is generated.

## Unit tests
Use #unit tests* to achieve the above mentioned principles. The test coverage should be high but not 100%.

Use TEST-SEAM statements if it is the best way to write a good test. Use test classes or parameters in normal classes if this appears to be better.

## Requirements

Formal *requirements* are used to keep track of this applications.

Add the ID of an *requirement* at the part of the code where it is fullfilled. This can be in the *code*, in the *unit test* or in both.

## Coding style
The main means to achieve quality is a good test coverage. All other techniques can be used if they help or ommited if they only add complexity or reduce readability.

Names for variables and methods should be easy to read. Prefixes can be used or ommited. There are often arguments to use g_ for global variables. Parameters have typically no prefix, unless it appears to help if they have.


