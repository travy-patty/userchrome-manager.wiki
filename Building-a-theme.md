While you can begin with any theme made for userChrome Manager, we will take you through the steps to build a very basic theme using an example theme.

## Setting up the Development Environment
Themes are folders inside the `themes` folder, then packaged and distributed through ZIP file archives. To start, we can use the `example_theme` folder that is supplied in the root of this repository.

The following theme has the following content structure:
```
example_theme/
             /install.rdf
             /chrome.manifest
             /chrome.sys.mjs
             /userChrome.css
             /chrome/
                    /content/
                            /JS/
                               /example.uc.js
                    /skin/
                         /example.css
```
We'll want to generally keep the file structure similar to the one above.

Placing a `preivew.png` and `icon.png` will be automatically detected in the Options window and is optional.

## Create the Install Manifest
Open the file called `install.rdf` that's at the top of your theme's folder hierarchy and you should see the following template:
```rdf
<?xml version="1.0"?>
<!-- This Source Code Form is subject to the terms of the Mozilla Public
   - License, v. 2.0. If a copy of the MPL was not distributed with this
   - file, You can obtain one at http://mozilla.org/MPL/2.0/. -->


<RDF xmlns="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
     xmlns:em="http://www.mozilla.org/2004/em-rdf#">

    <Description about="urn:mozilla:install-manifest">
        <em:id>{XXXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX}</em:id>
        <em:version>1.0</em:version>

        <!-- Target Application this theme can install into,
        with minimum and maximum supported versions. -->
        <em:targetApplication>
            <Description>
                <em:minVersion>140.0</em:minVersion>
                <em:maxVersion>*</em:maxVersion>
            </Description>
        </em:targetApplication>

        <!-- Front End MetaData -->
        <em:name>Sample Theme</em:name>
        <em:internalName>sample</em:internalName>
        <em:description>The best theme ever that does great things</em:description>
        <em:creator>Your Theme Here</em:creator>
        <em:homepageURL>https://github.com/travy-patty/userchrome-manager</em:homepageURL>
    </Description>

</RDF>
```

### Property Reference
#### id
The ID of the theme, which must be a UUID you can generate a UUID using [https://www.famkruithof.net/uuid/uuidgen](https://www.famkruithof.net/uuid/uuidgen).

**Examples**
```rdf
<em:id>{daf44bf7-a45e-4450-979c-91cf07434c3d}</em:id>
```
#### version
A version string identifying the version of the skin.

**Examples**
```rdf
<em:version>2.0</em:version>
 
<em:version>1.0.2</em:version>
 
<em:version>0.4.1.20260515</em:version>
```
#### targetApplication
An object specifying a browser, meaning the theme will work with the browser identified by the id property (`em:id`) specified, the minimum version (`<em:minVersion>`) up to the maximum version (`<em:maxVersion>`). Adding the id property will make the theme only compatible with the browser name that was set, excluding this property will allow all browsers to be compatible.

The `minVersion` and `maxVersion` must be specified for the theme to be valid.


**Examples**
```rdf
<!-- Only loads in "Nocturne" browser -->
<em:targetApplication>
    <Description>
        <em:id>Nocturne</em:id>
        <em:minVersion>140.0</em:minVersion>
        <em:maxVersion>*</em:maxVersion>
    </Description>
</em:targetApplication>
```

#### excludeApplication
An object specifying browsers to be excluded from being compatible with the theme, with the excluded browser being identified with the id property.

**Examples**
```rdf
<!-- All browsers except LibreWolf -->
<em:excludeApplication>
    <Description>
        <em:id>LibreWolf</em:id>
    </Description>
</em:excludeApplication>
```

#### name
The name of the theme; intended for display in the UI.

#### internalName
The internal name of the theme; intended for the manager's codebase to handle themes.

#### description
A short description of the theme - intended for display in the user interface. This description should fit on one short line of text.

#### creator
The name of the creator/principal developer - intended for display in the user interface.

#### homepageURL
A link to the add-on's home page - intended for display in the user interface.

## Create a Chrome Manifest
The Chrome Manifest is the file that helps maps these Chrome URIs to your theme's files.

Open the file called `chrome.manifest` and you should see the following:
```
content     userchrome                              ./

content     userscripts                             chrome/content/JS/

skin        exampletheme    sample                  chrome/skin/
content     exampletheme    chrome/content          contentaccessible=yes
```

`content userchrome` - **REQUIRED** maps the theme files (e.g. `install.rdf` and `chrome.sys.mjs`) to `chrome://userchrome/content/` where userChrome Manager can import them to be used in Firefox.

`content userscripts` - maps userScripts to `chrome://userscripts/content/` for fx-autoconfig to import them and be used in Firefox.

`skin exampletheme sample` - maps CSS and images to `chrome://exampletheme/content/`, the third column needs to match your theme's `internalName` value from the install manifest above.

`content exampletheme` - maps other files such as XHTML pages and windows to `chrome://exampletheme/content` to be able to be used to import XHTML, JS, CSS or other files.

## Create a userChrome stylesheets
The userChrome Stylesheets (`userChrome.css` and `userContent.css`) on the root of the theme's folder is what userChrome Manager uses to register the theme's styling.

`userChrome.css` - Modifies the browser's UI and not the page content.

`userContent.css` - Modifies internal pages such as `about:config` and `about:newtab`

You can put all your CSS styling in these respective files, or for organizing purposes use `@import` to the `/chrome/` folder.

## Create a Chrome import script
`chrome.sys.mjs` is for executing code before the browser UI starts, for example registering additional chrome manifests or setting config preferences.

The file should be a blank template:
```js
{
}
```

This is a optional file to create.

## Test
userChrome Manager options should detect folders in the `themes` folder with a valid `install.rdf`. You can move the folder of your theme to the `1themes` folder to install it. You can test the theme by applying it with the "Use Themes" button when selecting on it.

You can now go back and create additional changes to your theme, restart Firefox and clear cache to see your updates.


## Package
Now that your theme work's you can package it and distibuting it by zipping up the **contents** of your theme folder as a ZIP.