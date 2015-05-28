The WSOL Renderer web control is used to resolve templates decorated with the TemplateDescriptor attribute to display corresponding content models. The renderer is capable of displaying many varieties of templates so long as they have a template for its model or a derived model allowing a single instance to render a detail page for all smart forms on the site. The renderer can also display a mixed list of IContent which can be used to create an unordered list.

The WSOL renderer is only designed to work with models which derive from the IContent class that have an associated XmlConfigId set by the ContentDescriptor attribute.

Below is an example to display a single item

```
<WSOL:Renderer ID="rDynamicContent" runat="server" />

/// CS file
rDynamicContent.Item = this.GetDynamicContent();
```

Example of multiple items

```
<WSOL:Rendered ID="rList" runat="server" />

/// CS

var criteria = this.GetContentCriteria();
criteria.AddFilter(Ektron.Cms.Common.ContentProperty.Id, Ektron.Cms.Common.CriteriaFilterOperator.GreaterThan, 0);

var items = criteria.GetContent();

rList.ItemList = items;
```

## Tagging
Tags are used to get specific templates such as a list template, mobile template, related content template. These tags are passed to the WSOL:Renderer by either the **TagString** property which is comma delimited, or the **Tags** string array.

The more tags a template matches with the renderer, the higher its ranking. 

For example see below:

```
/// CS Code
[TemplateDescriptor(Path="~/views/BlogContent/Callout.ascx", Default= false, Tags = new string[] { "Callout", "ListView" }]
public partial class Callout_Template : ControlBase<BlogContent>

[TemplateDescriptor(Path="~/views/BlogContent/ListView.ascx", Default= false, Tags = new string[] {  "ListView" }]
public partial class ListView_Template : ControlBase<BlogContent>

/// Renderer

<WSOL:Renderer runat="server" TagString="Callout,ListView" />
```

The callout template would be preferred over the list view template as it had more tag matches.

### Customizing the Resolved Template
 The renderer has an event to customize which template renders the content by utilizing an **OnTemplateResolved** delegate.

```
<WSOL:Renderer runat="server" OnTemplateResolved ="HandleResolved" />

/// CS Code
    protected WSOL.EktronCms.ContentMaker.Attributes.TemplateDescriptorAttribute HandleResolved(WSOL.EktronCms.ContentMaker.Attributes.TemplateDescriptorAttribute T, string[] Tags, IContent Item)
    {
        return T; // just return what was resolved, but you could also do your own logic here and return another TemplateDescriptorAttribute object
    }
```
### Handling null content
IContent may be null for a couple of reasons, the first is the dynamic item may be private and the user is logged in and doesn't not have access. The second is the a bad dynamic parameter was passed. In either case an **OnNullContent" event allows for a custom message to be displayed. The default behavior is no content displays.

```
   <WSOL:Renderer runat="server" OnNullContent="HandleNull" />

    /// CS Code
    protected void HandleNull(HtmlTextWriter writer)
    {
          writer.Writer("No content found");
    }
```