# Using the ThemeInfo API
If you want to access your theme's manifest when using your theme, you can use the `ThemeInfo` JS module.

## ThemeInfo.getThemeInstall(`string`) -> `string`
```js
let { ThemeInfo } = ChromeUtils.importESModule("chrome://uchrmjs/content/modules/ThemeInfo.sys.mjs");

console.log(ThemeInfo.getThemeInstall("version")); // returns manifest version
```