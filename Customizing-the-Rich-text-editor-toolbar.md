To provide a better experience for content editors, you can customize the toolbar of the [Rich text](https://github.com/Kentico/ems-mvc-components/tree/master/Kentico.InlineEditor.RichText) inline editor to display a specific set of [buttons and format options](https://www.froala.com/wysiwyg-editor/docs/options). You can configure the inline editor to display different toolbar for each widget.

## 1. Define toolbar configurations

Within your MVC project, create a JavaScript file for the toolbar configurations. It is recommended to store this file in the `~/Scripts` folder of your project. In this file, define the [toolbar options](https://www.froala.com/wysiwyg-editor/docs/options) for each configuration as seen in the code example below.

To customize the default [Rich text](https://github.com/Kentico/ems-mvc-components/tree/master/Kentico.Widget.RichText) widget provided in the repository, define the _default_ configuration.
```JavaScript
(function (pageBuilder) {
    var richTextEditor = pageBuilder.richTextEditor = pageBuilder.richTextEditor || {};
    var configurations = richTextEditor.configurations = richTextEditor.configurations || {};
    // Overrides the configuration of the default 'Kentico.Widget.RichText'
    // and sets to toolbar to be visible at all times
    configurations["default"] = {
        toolbarVisibleWithoutSelection: true,
        toolbarInline: true
    };

    // Defines a new configuration for a simple toolbar with only formatting
    // options and disables the inline design of the toolbar
    configurations["simple"] = {
        toolbarButtons: ['paragraphFormat', '|', 'bold', 'italic', 'underline', '|', 'align', 'formatOL', 'formatUL'],
        paragraphFormatSelection: true,
        toolbarVisibleWithoutSelection: true,
        toolbarInline: false
    };
})(window.kentico.pageBuilder);
```

Include the script containing the configurations into the layout of your pages (e.g. `~/Views/Shared/_Layout.cshtml`). The toolbar configuration script needs to be registered after page builder scripts.
```csharp
@using Kentico.PageBuilder.Web.Mvc

...

@* Register page builder scripts *@
@Html.Kentico().PageBuilderScripts()

@* Register the toolbar configuration script *@
@if(Context.Kentico().PageBuilder().EditMode)
{
    @Scripts.Render("~/Scripts/MyComponentsConfiguration.js")
}
```

## 2. Use defined configurations in widgets
When rendering the [Rich text](https://github.com/Kentico/ems-mvc-components/tree/master/Kentico.InlineEditor.RichText) inline editor in a view of a widget, specify a configuration name as a parameter of the __RichTextEditor__ method:
```csharp
@using Kentico.PageBuilder.Web.Mvc

Html.Kentico().RichTextEditor(propertyName, "simple");
```

Now, whenever you add widgets containing the [Rich text](https://github.com/Kentico/ems-mvc-components/tree/master/Kentico.InlineEditor.RichText) inline editor to a page through the page builder, you will see a customized toolbar for each widget.
