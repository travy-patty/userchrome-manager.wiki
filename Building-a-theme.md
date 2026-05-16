While you can begin with any theme made for userChrome Manager, we will take you through the steps to build a very basic theme - one which updates color of the text in the Menu Bar in Firefox.

## Setting up the Development Environment
Themes are folders inside the `themes` folder, then packaged and distributed through ZIP file archives. To start, we can use the `example_theme` folder that is supplied in the root of this repository.

The following theme has the following content structure:
```
example_theme/
             /install.rdf
             /chrome.manifest
             /chrome.sys.mjs
             /icon.png
             /preview.png
             /userChrome.css
             /chrome/
```
We'll want to generally keep the file structure similar to the one above.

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
        <!-- Firefox -->
        <em:targetApplication>
            <Description>
                <em:id>Firefox</em:id>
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
An object specifying a browser, meaning the theme will work with the browser identified by the id property (`em:id`) specified, the minimum version (`<em:minVersion>`) up to the maximum version (`<em:maxVersion>`). All three of these properties are required.

The `minVersion` and `maxVersion` must be specified for the theme to be valid.