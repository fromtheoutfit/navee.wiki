<table style="width: 100%">
    <thead>
        <th>General Parameters</th>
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
            <td><a href='breadcrumbs'>breadcrumbs</a></td>
            <td>boolean</td>
            <td>false</td>
        </tr>
        <tr>
            <td><a href="#class">class</a></td>
            <td>string</td>
            <td>null</td>
        </tr>
        <tr>
            <td><a href="#disableactiveclass">disableActiveClass</a></td>
            <td>boolean</td>
            <td>false</td>
        </tr>
        <tr>
            <td><a href="#id">id</a></td>
            <td>string</td>
            <td>null</td>
        </tr>
        <tr>
            <td><a href="#ignoreincludeinnavigation">ignoreIncludeInNavigation</a></td>
            <td>boolean</td>
            <td>false</td>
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
            <td><a href='#startwithactive'>startWithActiveNode</a></td>
            <td>boolean</td>
            <td>false</td>
        </tr>
        <tr>
            <td><a href="#startwithancestorofactive">startWithAncestorOfActive</a></td>
            <td>boolean</td>
            <td>false</td>
        </tr>
        <tr>
            <td><a href="#startwithchildrenofactive">startWithChildrenOfActive</a></td>
            <td>boolean</td>
            <td>false</td>
        </tr>
        <tr>
            <td><a href="startwithsiblingsofactive">startWithSiblingsOfActive</a></td>
            <td>boolean</td>
            <td>false</td>
        </tr>
        <tr>
            <td><a href="#startxlevelsaboveactive">startXLevelsAboveActive</a></td>
            <td>boolean</td>
            <td>false</td>
        </tr>
        <tr>
            <td><a href="#wraptype">wrapType</a></td>
            <td>string</td>
            <td>ul</td>
        </tr>
    </tbody>
</table>

## activeClass
The class name you would like to associate with the [active node](/fromtheoutfit/navee/wiki/Terminology#active-node).

    'activeClass' : 'YOUR_ACTIVE_CLASS'

## activeClassOnAncestors
Determines if you'd like to include an active class on the [ancestors](/fromtheoutfit/navee/wiki/Terminology#ancestors) of the [active node](/fromtheoutfit/navee/wiki/Terminology#active-node).

    'activeClassOnAncestors' : true

## ancestorActiveClass
The class name you would like to associate with the [ancestors](/fromtheoutfit/navee/wiki/Terminology#ancestors) of your [active node](/fromtheoutfit/navee/wiki/Terminology#active-node). Requires [activeClassOnAncestors](#activeclassonancestors) to be true.

    'ancestorActiveClass' : 'YOUR_ANCESTOR_ACTIVE_CLASS_NAME'

## breadcrumbs
Build breadcrumbs to the [active node](/fromtheoutfit/navee/wiki/Terminology#active-node).

##### Example
    {% set navConfig = {
        'breadcrumbs' : true,
    } %}
    {{ craft.navee.nav('mainNavigation', navConfig) }}

###### Full Navigation
    - Item 1
        - Item 1.1
            - Item 1.1.1
            - Item 1.1.2
                - Item 1.1.2.1
                - Item 1.1.2.2 (ACTIVE NODE)
            - Item 1.1.3
        - Item 1.2
    - Item 2
        - Item 2.1
        - Item 2.2

###### Result
    - Item 1
    - Item 1.1
    - Item 1.1.2
    - Item 1.1.2.2 (ACTIVE NODE)

## class
A class name which will be added to the outermost [wrapper](#wraptype) of your [navigation](/fromtheoutfit/navee/wiki/Terminology#navigation).

    'class' : 'YOUR_CLASS_NAME'

## disableActiveClass
When set to true, no [nodes](/fromtheoutfit/navee/wiki/Terminology#node) will be given an active class.

    'disableActiveClass' : true

## id
An id which will be added to the outermost [wrapper](#wraptype) of your [navigation](/fromtheoutfit/navee/wiki/Terminology#navigation).

    'id' : 'YOUR_ID'

## ignoreIncludeInNavigation
Each [node](/fromtheoutfit/navee/wiki/Terminology#node) has an optional "Include In Navigation" setting within the control panel. This parameter allows you to override the setting from within the [node](/fromtheoutfit/navee/wiki/Terminology#node).

    'ignoreIncludeInNavigation' : true

## maxDepth
The maximum [depth](/fromtheoutfit/navee/wiki/Terminology#depth) of a [navigation](/fromtheoutfit/navee/wiki/Terminology#navigation) from the [root node](/fromtheoutfit/navee/wiki/Terminology#root-node).

    'maxDepth' : 3

## startDepth : integer
The [depth](/fromtheoutfit/navee/wiki/Terminology#depth) at which to start your [navigation](/fromtheoutfit/navee/wiki/Terminology#navigation).

    'startDepth' : 2

## startWithActive
Start your [navigation](/fromtheoutfit/navee/wiki/Terminology#navigation) with the [active node](/fromtheoutfit/navee/wiki/Terminology#active-node).

##### Example
    {% set navConfig = {
        'startWithActive' : true,
    } %}
    {{ craft.navee.nav('mainNavigation', navConfig) }}

###### Full Navigation
    - Item 1
        - Item 1.1 (ACTIVE NODE)
            - Item 1.1.1
            - Item 1.1.2
                - Item 1.1.2.1
                - Item 1.1.2.2
            - Item 1.1.3
        - Item 1.2
    - Item 2
        - Item 2.1
        - Item 2.2

###### Result
    - Item 1.1 (ACTIVE NODE)
        - Item 1.1.1
        - Item 1.1.2
            - Item 1.1.2.1
            - Item 1.1.2.2
        - Item 1.1.3

## startWithAncestorOfActive
Start your [navigation](/fromtheoutfit/navee/wiki/Terminology#navigation) with the [root node](/fromtheoutfit/navee/wiki/Terminology#root-node) of the [branch](/fromtheoutfit/navee/wiki/Terminology#branch) in which the [active node](/fromtheoutfit/navee/wiki/Terminology#active-node) exists.

##### Example
    {% set navConfig = {
        'startWithAncestorOfActive' : true,
    } %}
    {{ craft.navee.nav('mainNavigation', navConfig) }}

###### Full Navigation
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

###### Result
    - Item 1
        - Item 1.1
            - Item 1.1.1
            - Item 1.1.2 (**Active Node**)
                - Item 1.1.2.1
                - Item 1.1.2.2
            - Item 1.1.3
        - Item 1.2

## startWithChildrenOfActive
Start your [navigation](/fromtheoutfit/navee/wiki/Terminology#navigation) with the [children](/fromtheoutfit/navee/wiki/Terminology#children) of the [active node](/fromtheoutfit/navee/wiki/Terminology#active-node).

##### Example
    {% set navConfig = {
        'startWithChildrenOfActive' : true,
    } %}
    {{ craft.navee.nav('mainNavigation', navConfig) }}

###### Full Navigation
    - Item 1
        - Item 1.1 (ACTIVE NODE)
            - Item 1.1.1
            - Item 1.1.2
                - Item 1.1.2.1
                - Item 1.1.2.2
            - Item 1.1.3
        - Item 1.2
    - Item 2
        - Item 2.1
        - Item 2.2

###### Result

    - Item 1.1.1
    - Item 1.1.2
        - Item 1.1.2.1
        - Item 1.1.2.2
    - Item 1.1.3

## startWithSiblingsOfActive
Start your [navigation](/fromtheoutfit/navee/wiki/Terminology#navigation) with the [siblings](/fromtheoutfit/navee/wiki/Terminology#siblings) of the [active node](/fromtheoutfit/navee/wiki/Terminology#active-node).

##### Example
    {% set navConfig = {
        'startWithSiblingsOfActive' : true,
    } %}
    {{ craft.navee.nav('mainNavigation', navConfig) }}

###### Full Navigation
    - Item 1
        - Item 1.1 (ACTIVE NODE)
            - Item 1.1.1
            - Item 1.1.2
                - Item 1.1.2.1
                - Item 1.1.2.2
            - Item 1.1.3
        - Item 1.2
    - Item 2
        - Item 2.1
        - Item 2.2

###### Result

    - Item 1.1 (ACTIVE NODE)
        - Item 1.1.1
        - Item 1.1.2
            - Item 1.1.2.1
            - Item 1.1.2.2
        - Item 1.1.3
    - Item 1.2

## startXLevelsAboveActive
Start your [navigation](/fromtheoutfit/navee/wiki/Terminology#navigation) x levels above the [active node](/fromtheoutfit/navee/wiki/Terminology#active-node).

##### Example
    {% set navConfig = {
        'startXLevelsAboveActive' : 1,
    } %}
    {{ craft.navee.nav('mainNavigation', navConfig) }}

###### Full Navigation
    - Item 1
        - Item 1.1
            - Item 1.1.1
            - Item 1.1.2 (ACTIVE NODE)
                - Item 1.1.2.1
                - Item 1.1.2.2
            - Item 1.1.3
        - Item 1.2
    - Item 2
        - Item 2.1
        - Item 2.2

###### Result
    - Item 1.1
        - Item 1.1.1
        - Item 1.1.2 (ACTIVE NODE)
            - Item 1.1.2.1
            - Item 1.1.2.2
        - Item 1.1.3
    - Item 1.2

## wrapType : string
When using craft.navee.nav() by default your nodes will be presented in an unordered list. If you'd like to override this with something like an ordered list, you can pass the wrapType parameter.

    'wrapType' : 'ol'