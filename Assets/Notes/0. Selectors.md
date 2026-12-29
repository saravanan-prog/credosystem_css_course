## CSS Selector

A CSS selector is used to select HTML elements that you want to style.

## Types of CSS Selectors


### ***1. Basic CSS Selectors***

| Selector  | Syntax       | Purpose                        |
| --------- | ------------ | ------------------------------ |
| Universal | `*`          | Selects all elements           |
| Element   | `p`          | Selects all paragraph elements |
| ID        | `#header`    | Selects an element by ID       |
| Class     | `.container` | Selects elements by class      |
| Grouping  | `h1, p`      | Selects multiple elements      |

### ***2. Combinator Selectors***

| Selector         | Syntax    | Purpose                                  |
| ---------------- | --------- | ---------------------------------------- |
| Descendant       | `div p`   | Selects all p elements inside div        |
| Child            | `div > p` | Selects direct child p elements          |
| Adjacent sibling | `h1 + p`  | Selects the immediately following p      |
| General sibling  | `h1 ~ p`  | Selects all following sibling p elements |

### ***3. Attribute Selectors***


| Selector      | Syntax               | Purpose                         |
| ------------- | -------------------- | ------------------------------- |
| Has attribute | `input[type]`        | Selects elements having type    |
| Exact value   | `input[type="text"]` | Selects text inputs             |
| Starts with   | `[class^="box"]`     | Attribute value starts with box |
| Ends with     | `[class$="box"]`     | Attribute value ends with box   |
| Contains      | `[class*="box"]`     | Attribute value contains box    |


### **4. Pseudo-class Selectors**

| Selector        | Purpose                         |
| --------------- | ------------------------------- |
| `:hover`        | Mouse moves over an element     |
| `:focus`        | Element receives focus          |
| `:active`       | Element is being activated      |
| `:visited`      | Visited link                    |
| `:first-child`  | First child element             |
| `:last-child`   | Last child element              |
| `:nth-child(n)` | Selects based on child position |
| `:not()`        | Excludes matching elements      |
| `:checked`      | Checked checkbox or radio       |
| `:disabled`     | Disabled form element           |
| `:required`     | Required form element           |



### **5. Pseudo-element Selectors**

| Selector         | Purpose                        |
| ---------------- | ------------------------------ |
| `::before`       | Adds content before an element |
| `::after`        | Adds content after an element  |
| `::first-letter` | Selects first letter           |
| `::first-line`   | Selects first line             |
| `::placeholder`  | Styles placeholder text        |
| `::selection`    | Styles selected text           |