There are two ways to build you navigation with Navee. The [simple](#simple) method, and the [custom](#custom) method.

## Simple
The simple method will hand rolling most the html for you. It assumes you are building your navigation using nested unordered lists and will apply active classes for you as necessary.

Your simple navigation can be customized by assing any of the [available parameters](Parameters).

##### Examples

###### VERY simple.

    {{ craft.navee.nav('mainNavigation') }}

###### Still simple, but with parameters.

    {% set navConfig = {
        'startWithActiveNode' : true,
        'maxDepth' : 2,
        'activeClassOnAncestors' : true,
        'ancestorActiveClass' : 'activeAncestor',
    } %}
    {{ craft.navee.nav('mainNavigation', navConfig) }}

## Custom
If you'd like to customize the output of the html for your navigation - you can use