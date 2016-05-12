<table style="width: 100%">
    <thead>
        <th>Parameter</th>
        <th>Type</th>
        <th>Default</th>
    </thead>
    <tbody>
        <tr>
            <td><a href="#activeclass">activeClass</a></td>
            <td>string</td>
            <td>active</td>
        </tr>
    </tbody>
</table>

## activeClass
The class name you would like to associate with the active node.

## maxDepth
The maximum depth of a navigation from the root node.

    maxDepth : 3

## startDepth : integer
The depth at which to start your navigation.

    startDepth : 2

## startWithAncestorOfActive
Start your navigation with the root node ancestor of the branch in which the active node exists.

> **Type**: Boolean
> **Default**: false

    startWithAncestorOfActive : true

### Example : startWithAncestorOfActive
    {% set navConfig = {
        'startWithAncestorOfActive' : true,
    } %}
    {{ craft.navee.nav('mainNavigation', navConfig) }}

### Full Navigation
* Item 1
    * Item 1.1
        * Item 1.1.1
        * Item 1.1.2 (**Active Node**)
            * Item 1.1.2.1
            * Item 1.1.2.2
        * Item 1.1.3
    * Item 1.2
* Item 2
    * Item 2.1
    * Item 2.2

### Result
* Item 1
    * Item 1.1
        * Item 1.1.1
        * Item 1.1.2 (**Active Node**)
            * Item 1.1.2.1
            * Item 1.1.2.2
        * Item 1.1.3
    * Item 1.2

## startXLevelsAboveActive
Start your navigation x levels above the active node

> **Type**: Integer
> **Default**: 0

    startXLevelsAboveActive : true

### Example
    {% set navConfig = {
        'startXLevelsAboveActive' : 1,
    } %}
    {{ craft.navee.nav('mainNavigation', navConfig) }}

#### Full Navigation
    - Item 1
        - Item 1.1
            - Item 1.1.1
            - Item 1.1.2 (**Active Node**)
                - Item 1.1.2.1
                - Item 1.1.2.2
            - Item 1.1.3
        - Item 1.2
    - Item 2
        - Item 2.1
        - Item 2.2

#### Result
    - Item 1.1
        - Item 1.1.1
        - Item 1.1.2 (**Active Node**)
            - Item 1.1.2.1
            - Item 1.1.2.2
        - Item 1.1.3
    - Item 1.2