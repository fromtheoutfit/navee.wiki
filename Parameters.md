<table style="width: 100%">
    <thead>
        <th>Name</th>
        <th>Type</th>
        <th>Default</th>
    </thead>
    <tbody>
        <tr>
            <td><a href="#activeclass">activeClass</a></td>
            <td>string</td>
            <td>active</td>
        </tr>
        <tr>
            <td><a href="#activeclassonancestors">activeClassOnAncestors</a></td>
            <td>boolean</td>
            <td>false</td>
        </tr>
        <tr>
            <td><a href="#ancestoractiveclass">ancestorActiveClass</a></td>
            <td>string</td>
            <td>active</td>
        </tr>
        <tr>
            <td><a href="#class">class</a></td>
            <td>string</td>
            <td>null</td>
        </tr>
        <tr>
            <td><a href="#maxdepth">maxDepth</a></td>
            <td>integer</td>
            <td>0</td>
        </tr>
        <tr>
            <td><a href="#startdepth">startDepth</a></td>
            <td>integer</td>
            <td>0</td>
        </tr>
        <tr>
            <td><a href="#startwithancestorofactive">startWithAncestorOfActive</a></td>
            <td>boolean</td>
            <td>false</td>
        </tr>
        <tr>
            <td><a href="#startxlevelsaboveactive">startXLevelsAboveActive</a></td>
            <td>boolean</td>
            <td>false</td>
        </tr>
    </tbody>
</table>

## activeClass
The class name you would like to associate with the active node.

## activeClassOnAncestors
Determines if you'd like to include an active class on the ancestors of the active node.

## ancestorActiveClass
The class name you would like to associate with the ancestors of your active node. Requires [activeClassOnAncestors](#activeclassonancestors) to be true.

## class
A class name which will be added to the outermost [wrapper](#wraptype) of your navigation.

## maxDepth
The maximum depth of a navigation from the root node.

    maxDepth : 3

## startDepth : integer
The depth at which to start your navigation.

    startDepth : 2

## startWithAncestorOfActive
Start your navigation with the root node ancestor of the branch in which the active node exists.

### Example : startWithAncestorOfActive
    {% set navConfig = {
        'startWithAncestorOfActive' : true,
    } %}
    {{ craft.navee.nav('mainNavigation', navConfig) }}

### Full Navigation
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

### Result
    - Item 1
        - Item 1.1
            - Item 1.1.1
            - Item 1.1.2 (**Active Node**)
                - Item 1.1.2.1
                - Item 1.1.2.2
            - Item 1.1.3
        - Item 1.2

## startXLevelsAboveActive
Start your navigation x levels above the active node

### Example : startXLevelsAboveActive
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