# Table Elements in FastODS
TODO.

# Styles in FastODS
## Overview

| ODS location | used in FastODS? | Use cases |
| --- | --- | --- |
| ```document-content > automatic-styles``` | No | Reserved for future anonymous builders: ```Style.builder()...``` |
| ```document-styles > styles``` | Yes | Default styles (```<style:default-page-layout>``` and ```<style:default-style>```), data styles (```<number:...-style>```) and named styles (```<style:style>```) |
| ```document-styles > automatic-styles``` | Yes | Only for page layout of master styles: ```<style:page-layout>``` |
| ```document-styles > master-styles``` | Yes |  Named ```<style:master-page>```s |

## Styles
FastODS may use the following ```style:family``` values: ```table```, ```table-cell```, ```table-column```, ```table-row```, ```paragraph``` and ```text```.

### [Data Styles](http://docs.oasis-open.org/office/v1.2/os/OpenDocument-v1.2-os-part1.html#__RefHeading__1416346_253892949)
| ODS location | ODS element | FastODS class | FastODS output method |
| --- | --- | --- | --- | --- |
| ```document-styles > styles``` | ```<number:...-style>``` | ```DataStyle``` | ```appendXMLToStylesEntry``` |
| *idem* | [```<number:boolean-style>```](http://docs.oasis-open.org/office/v1.2/os/OpenDocument-v1.2-os-part1.html#element-number_boolean-style) | ```BooleanStyle``` | *idem* |
| *idem* | [```<number:currency-style>```](http://docs.oasis-open.org/office/v1.2/os/OpenDocument-v1.2-os-part1.html#element-number_currency-style) | ```CurrencyStyle``` | *idem* |
| *idem* | [```<number:date-style>```](http://docs.oasis-open.org/office/v1.2/os/OpenDocument-v1.2-os-part1.html#element-number_date-style) | ```DateStyle``` | *idem* |
| *idem* | [```<number:number-style>```](http://docs.oasis-open.org/office/v1.2/os/OpenDocument-v1.2-os-part1.html#element-number_number-style) | ```NumberStyle``` | *idem* |
| *idem* | *idem* | ```FractionStyle``` | *idem* |
| *idem* | *idem* | ```ScientificNumberStyle``` | *idem* |
| *idem* | [```<number:percentage-style>```](http://docs.oasis-open.org/office/v1.2/os/OpenDocument-v1.2-os-part1.html#element-number_percentage-style) | ```PercentageStyle``` | *idem* |
| *idem* | [```<number:text-style>```](http://docs.oasis-open.org/office/v1.2/os/OpenDocument-v1.2-os-part1.html#element-number_text-style) | *absent* | *absent* |
| *idem* | [```<number:time-style>```](http://docs.oasis-open.org/office/v1.2/os/OpenDocument-v1.2-os-part1.html#element-number_time-style) | ```TimeStyle``` | *idem* |

### [Table Elements Styles](http://docs.oasis-open.org/office/v1.2/os/OpenDocument-v1.2-os-part1.html#__RefHeading__1416346_253892949)
| ODS location | ODS element | FastODS class | FastODS output method | Comment |
| --- | --- | --- | --- | --- | --- | 
| ```document-styles > styles``` | ```<style:style>``` | ```StyleTag``` | ```appendXMLToContentEntry``` | wrong ouput: should be ```appendXMLToStylesEntry``` |
| *idem* | ```<style:style style:family="table">``` | ```TableStyle``` | *idem* | *idem* | ```appendXMLToStylesEntry``` |
| *idem* | ```<style:style style:family="table-cell">``` | ```TableCellStyle``` | *idem* | *idem* |
| *idem* | ```<style:style style:family="table-column">``` | ```TableColumnStyle``` | *idem* | *idem* |
| *idem* | ```<style:style style:family="table-row">``` | ```TableRowStyle``` | *idem* | *idem* |
| *idem* | ```<style:style style:family="table-column">``` | ```TableColumnStyle``` | *idem* | *idem* |

### [Text and Paragraph Elements Styles](http://docs.oasis-open.org/office/v1.2/os/OpenDocument-v1.2-os-part1.html#__RefHeading__1416346_253892949)
| ODS location | ODS element | FastODS class | FastODS output method | Comment |
| --- | --- | --- | --- | --- | --- | 
| ```document-styles > styles``` | ```<style:style>``` | ```StyleTag``` | ```appendXMLToContentEntry``` | wrong ouput: should be ```appendXMLToStylesEntry``` |
| *idem* | ```<style:style style:family="paragraph">``` | *absent* | *absent* | |
| *idem* | ```<style:style style:family="text">``` | ```TextStyle``` | ```appendXMLToContentEntry``` | wrong ouput: should be ```appendXMLToStylesEntry``` |
| *idem* | *idem* | *idem* | ```appendAnonymousXMLToContentEntry``` | ```style:text-properties``` used in ```<style:style style:family="table-cell">``` element and method above. Should create a ```TextProperties``` object! |

### Other Elements Styles
TODO. 

```PageStyle``` is a ```<style:master-page>``` and a ```<style:page-layout>``` element.
