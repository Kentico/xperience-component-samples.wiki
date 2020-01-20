If you want to add features to the [Rich text](https://github.com/Kentico/ems-mvc-components/tree/master/Kentico.InlineEditor.RichText) inline editor, you can create custom plugins. All [plugins available by Froala](https://www.froala.com/wysiwyg-editor/docs/plugins) are already included in the inline editor.

## 1. Implement plugins

Within your MVC project, create a JavaScript file for your plugins. It is recommended to store this file in the `~/Scripts` folder of your project. Within the file, implement the plugin according to the [Froala documentation](https://www.froala.com/wysiwyg-editor/docs/concepts/custom/plugin). You can find an example of a sample implementation below:

```JavaScript
(function (pageBuilder) {
    var richTextEditor = pageBuilder.richTextEditor = pageBuilder.richTextEditor || {};
    var plugins = richTextEditor.plugins = richTextEditor.plugins || [];

    var sampleButtonPlugin = function (FroalaEditor) {
            FroalaEditor.DefineIcon("sampleButtonIcon", { NAME: "star", SVG_KEY: "help" });
            FroalaEditor.RegisterCommand("sampleButton", {
                title: "Sample Button",
                icon: "sampleButtonIcon",
                callback: function () {
                    // Use the current context to work with the content of the inline editor.
                    console.log(this.html.get());
                }
            });
        };
    plugins.push(myButtonPlugin);
})(window.kentico.pageBuilder);
```

## 2. Use plugins in the toolbar
After you implement the plugin, you need to [customize the editor toolbar](https://github.com/Kentico/ems-mvc-components/wiki/Customizing-the-Rich-text-editor-toolbar) to show the button for the plugin and make it available to content editors.

```JavaScript
(function (pageBuilder) {
    var richTextEditor = pageBuilder.richTextEditor = pageBuilder.richTextEditor || {};
    var configurations = richTextEditor.configurations = richTextEditor.configurations || {};
    
    configurations["default"] = {
        toolbarButtons: ['sampleButton', ... ],
    };
})(window.kentico.pageBuilder);
```