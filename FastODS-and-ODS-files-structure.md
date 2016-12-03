# Table Elements in FastODS
TODO.

# Styles in FastODS
There is a strong constraint on LibreOffice compatibility, since LO does handle style declarations only if they are in specific elements.

## Overview
### With LO constraints 
| ODS location | used in FastODS? | Use cases |
| --- | --- | --- |
| ```document-content > automatic-styles``` | Yes | 1. all ```<style:style>``` tags in the document except named ```table-cell``` family<br/> 2. future anonymous builders for ```table-cell``` family: ```Style.builder()...``` |	
| ```document-styles > styles``` | Yes | 1. data styles (```<number:...-style>```)<br/>2.  named ```table-cell``` family styles ```<style:style>```<br/>3. ```table-cell``` family styles default style: ```<style:default-style>``` |
| ```document-styles > automatic-styles``` | Yes | Page layouts of master styles: ```<style:page-layout>``` and the ```text``` family styles of this layout (e.g. style of text span xin footer/header). |
| ```document-styles > master-styles``` | Yes |  All ```<style:master-page>```s |

*Note*: OO/LO has a very limited use and understanding of ```<style:default-style>``` tags.

### For information : ideal situation 
| <sub><sup>ODS location</sup></sub> | <sub><sup>used in FastODS?</sup></sub> | <sub><sup>Use cases</sup></sub> |
| --- | --- | --- |
| <sub><sup>```document-content > automatic-styles```</sup></sub> | <sub><sup>No | <sub><sup>Reserved for future anonymous builders: ```Style.builder()...``` |
| <sub><sup>```document-styles > styles``` | <sub><sup>Yes</sup></sub> | <sub><sup>Default styles (```<style:default-page-layout>``` and ```<style:default-style>```), data styles (```<number:...-style>```) and named styles (```<style:style>```)</sup></sub> |
| <sub><sup>```document-styles > automatic-styles```</sup></sub> | <sub><sup>Yes</sup></sub> | <sub><sup>Only for page layout of master styles: ```<style:page-layout>```</sup></sub> |
| <sub><sup>```document-styles > master-styles```</sup></sub> | <sub><sup>Yes</sup></sub> |  <sub><sup>Named ```<style:master-page>```s</sup></sub> |


## Styles
FastODS may use the following ```style:family``` values: ```table```, ```table-cell```, ```table-column```, ```table-row```, ```paragraph``` and ```text```.

### [Data Styles](http://docs.oasis-open.org/office/v1.2/os/OpenDocument-v1.2-os-part1.html#__RefHeading__1416346_253892949)
| ODS location | ODS element | FastODS class | FastODS output method |
| --- | --- | --- | --- | --- |
| ```document-styles > styles``` | ```<number:...-style>``` | ```DataStyle``` | ```appendXML``` |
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
| ODS location | ODS element | FastODS class | FastODS output method | 
| --- | --- | --- | --- | --- | --- | 
| ```document-styles > styles``` | ```<style:style>``` | ```StyleTag``` | ```appendXML``` |
| *idem* | ```<style:style style:family="table">``` | ```TableStyle``` | *idem* |
| *idem* | ```<style:style style:family="table-cell">``` | ```TableCellStyle``` | *idem* |
| *idem* | ```<style:style style:family="table-column">``` | ```TableColumnStyle``` | *idem* |
| *idem* | ```<style:style style:family="table-row">``` | ```TableRowStyle``` | *idem* |
| *idem* | ```<style:style style:family="table-column">``` | ```TableColumnStyle``` | *idem* |

### [Text and Paragraph Elements Styles](http://docs.oasis-open.org/office/v1.2/os/OpenDocument-v1.2-os-part1.html#__RefHeading__1416346_253892949)
| ODS location | ODS element | FastODS class | FastODS output method | Comment |
| --- | --- | --- | --- | --- | --- | 
| ```document-styles > styles``` | ```<style:style>``` | ```StyleTag``` | ```appendXML``` |
| *idem* | ```<style:style style:family="paragraph">``` | *absent* | *absent* | |
| *idem* | ```<style:style style:family="text">``` | ```TextStyle``` | ```appendXML``` |
| *idem* | ```<style:text-properties>``` | ```TextProperties``` |  ```appendXMLContent``` |

### Other Elements Styles
TODO. 

```PageStyle``` is a ```<style:master-page>``` and a ```<style:page-layout>``` element.
