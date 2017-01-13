<table style="width: 100%">
    <thead>
        <th>Name</th>
        <th>Type</th>
    </thead>
    <tbody>
        <tr>
            <td><a href="#accesskey">accessKey</a></td>
            <td>string</td>
        </tr>
        <tr>
            <td><a href="#active">active</a></td>
            <td>string</td>
        </tr>
        <tr>
            <td><a href="#ancestorActive">ancestorActive</a></td>
            <td>boolean</td>
        </tr>
        <tr>
            <td><a href="#assetid">assetId</a></td>
            <td>integer</td>
        </tr>
        <tr>
            <td><a href="#categoryid">categoryId</a></td>
            <td>integer</td>
        </tr>
        <tr>
            <td><a href="#class">Class</a></td>
            <td>string</td>
        </tr>
        <tr>
            <td><a href="#datecreated">dateCreated</a></td>
            <td>Craft\DateTime</td>
        </tr>
        <tr>
            <td><a href="#dateupdated">dateUpdated</a></td>
            <td>Craft\DateTime</td>
        </tr>
        <tr>
            <td><a href="#descendantactive">descendantActive</a></td>
            <td>boolean</td>
        </tr>
        <tr>
            <td><a href="#entryid">entryId</a></td>
            <td>integer</td>
        </tr>
        <tr>
            <td><a href="#haschildren">hasChildren</a></td>
            <td>boolean</td>
        </tr>
        <tr>
            <td><a href="#id">id</a></td>
            <td>integer</td>
        </tr>
        <tr>
            <td><a href="#idattr">idAttr</a></td>
            <td>string</td>
        </tr>
        <tr>
            <td><a href="#includeinnavigation">includeInNavigation</a></td>
            <td>boolean</td>
        </tr>
        <tr>
            <td><a href="#lft">lft</a></td>
            <td>integer</td>
        </tr>
        <tr>
            <td><a href="#link">link</a></td>
            <td>string</td>
        </tr>
        <tr>
            <td><a href="#linktype">linkType</a></td>
            <td>string</td>
        </tr>
        <tr>
            <td><a href="#level">level</a></td>
            <td>integer</td>
        </tr>
        <tr>
            <td><a href="#name">name</a></td>
            <td>string</td>
        </tr>
        <tr>
            <td><a href="#navigationid">navigationId</a></td>
            <td>integer</td>
        </tr>
        <tr>
            <td><a href="#passive">passive</a></td>
            <td>boolean</td>
        </tr>
        <tr>
            <td><a href="#rel">rel</a></td>
            <td>string</td>
        </tr>
        <tr>
            <td><a href="#rgt">rgt</a></td>
            <td>integer</td>
        </tr>
        <tr>
            <td><a href="#siblingactive">siblingActive</a></td>
            <td>boolean</td>
        </tr>
        <tr>
            <td><a href="#slug">slug</a></td>
            <td>string</td>
        </tr>
        <tr>
            <td><a href="#target">target</a></td>
            <td>string</td>
        </tr>
        <tr>
            <td><a href="#text">text</a></td>
            <td>string</td>
        </tr>
        <tr>
            <td><a href="#titleAttr">titleAttr</a></td>
            <td>string</td>
        </tr>
        <tr>
            <td><a href="#usergroups">userGroups</a></td>
            <td>array</td>
        </tr>
    </tbody>
</table>

## accessKey
The accesskey variable outputs any access key you have associated with a Navee node.

## active
A boolean determining if the current node is the [active node](Terminology#active-node).

## ancestorActive
A boolean determining if the [active node](Terminology#active-node) is an [ancestor](Terminology#ancestors) of the current node.

## assetId
If your node is using the Assets [link type](#link-type) this will contain the id of your selected asset.

## categoryId
If your node is using the Category [link type](#link-type) this will contain the id of your selected category.

## class
The class variable outputs any specific class you have associated with a Navee item. Additionally, this variable will contain the active class.

## dateCreated
The Craft\DateTime for the date the current node was created.

## dateUpdated
The Craft\DateTime for the date the current node was created.

## descendantActive
A boolean determining if the [active node](Terminology#active-node) is a [descendant](Terminology#descendants) of the current node.

## entryId
If your node is using the Entry [link type](#link-type) this will contain the id of your selected entry.

## hasChildren
Boolean which returns if a node has child nodes. This variable takes into consideration the state of the tree after all parameters have been passed.

## id
The id of your node Element. This should not be confused with the [idAttr](#idAttr) below.

## idAttr
If you added a unique id to your node in the control panel, this variable will access it.

## includeInNavigation
Returns the value you set for the include in navigation field in the control panel.

## lft
The nested set lft value for your node.

## link
The uri of the page you linked your node to.

## linkType
Navee supports creating links to assets, categories, entries as well as custom urls. This field will contain the selection for the current node.

## level
The nested set lft value for your node.

## name
The name variable outputs the name attribute associated with each Navee item (for use in an anchor tag).

## navigationId
The id of the navigation this node belongs to.

## passive
Returns whether this node is a [passive node](Terminology#passive-node).

## rel
The rel variable outputs the rel attribute associated with each Navee item (for use in an anchor tag).

## rgt
The nested set rgt value for your node.

## siblingActive
A boolean determining if the [active node](Terminology#active-node) is a [sibling](Terminology#siblings) of the current node.

## slug
A slugified version of the [title](#title).

## target
The target variable outputs the target attribute associated with each Navee item (for use in an anchor tag).

## text
The text that will accompany your link. For example:

    <a href="{{ node.link }}">{{ node.text }}</a>


## titleAttr
The titleAttr variable outputs the title attribute associated with each Navee item (for use in an anchor tag).

## userGroups
An array of user groups with permission to view this node.
