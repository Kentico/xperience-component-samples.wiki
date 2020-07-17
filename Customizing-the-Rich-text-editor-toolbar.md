To provide a better experience for content editors, you can customize the toolbar of the [Rich text](https://github.com/Kentico/ems-mvc-components/tree/master/Kentico.InlineEditor.RichText) inline editor to display a specific set of [buttons and format options](https://www.froala.com/wysiwyg-editor/docs/options). You can configure the inline editor to display different toolbar for each widget.

## 1. Define toolbar configurations

Within your MVC project, create a JavaScript file for the toolbar configurations. It is recommended to store this file in the `~/Scripts` folder of your project. In this file, define the [toolbar options](https://www.froala.com/wysiwyg-editor/docs/options) for each configuration as seen in the code example below. In addition to the listed options, you can use the `insertDynamicText` option in your configurations to include personalized text.

> :warning: Avoid using macro constants for toolbar option names (e.g. OPEN_INSERT_LINK_POPUP_COMMAND_NAME), as they are for internal purposes only. It is recommended to always use toolbar options as listed in the [Froala WYSIWYG documentation](https://www.froala.com/wysiwyg-editor/docs/options).

```JavaScript
(function (pageBuilder) {
    var richTextEditor = pageBuilder.richTextEditor = pageBuilder.richTextEditor || {};
    var configurations = richTextEditor.configurations = richTextEditor.configurations || {};
    // Overrides the "default" configuration of the widget, assuming you haven't specified a different configuration.
    // the below configuration adds the h5 and h6 values to the paragraphFormat and removes the code value.  Also sets the toolbar to be visible without selecting any text.
    configurations["default"] = {
        toolbarVisibleWithoutSelection: true,
        paragraphFormat: {
            N: "Normal",
            H1: "Headline 1",
            H2: "Headline 2",
            H3: "Headline 3",
            H4: "Headline 4",
            H5: "Headline 5",
            H6: "Headline 6",
        },
    };

    // Defines a new configuration for a simple toolbar with only formatting
    // options and disables the inline design of the toolbar
    configurations["simple"] = {
        toolbarButtons: ['paragraphFormat', '|', 'bold', 'italic', 'underline', '|', 'align', 'formatOL', 'formatUL'],
        paragraphFormatSelection: true,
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
When rendering the [Rich text](https://github.com/Kentico/ems-mvc-components/tree/master/Kentico.InlineEditor.RichText) inline editor in a view of a widget, specify a configuration name as a parameter of the __RichTextEditor__ method. If you do not specify any configuration, a default configuration (named _default_) is used.
```csharp
@using Kentico.PageBuilder.Web.Mvc
@using Kentico.Components.Web.Mvc.InlineEditors

@Html.Kentico().RichTextEditor(editablePropertyName, "simple");
```

Now, whenever you add widgets containing the [Rich text](https://github.com/Kentico/ems-mvc-components/tree/master/Kentico.InlineEditor.RichText) inline editor to a page through the page builder, you will see a customized toolbar for each widget.
