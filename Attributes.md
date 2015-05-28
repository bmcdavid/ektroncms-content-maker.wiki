# Attributes

## Content Descriptor Attribute (ContentDescriptor)
The content descriptor attribute is used to decorate content models which are tied to display user controls. These models are intended to handle much of the object property checking that are created by the content type. For example, a hyperlink property in a content type would normally require check for object.a != null and object.a.href != null anywhere it is used. With models, only the check in the model property is required and strongly typed user controls can safely access the href of the property without worrying about null reference exceptions.

The content descriptor has 3 properties:

1. **XmlConfigId** - required mapping the to Smart Form definition Id within the Ektron CMS Workarea.
2. **Description** - optional friendly reminder of the smart forms intention. (i.e. News Release)
3. **BackendContent** - optional boolean, that is used in conjunction with the WSOL:Renderer control. If set to true for things like glossaries or settings smart forms, the renderer will not display their contents.

[Full code example of a model.](https://github.com/bmcdavid/ektroncms-content-maker/blob/master/WSOL.EktronCms.ContentMaker.Samples/WSOL/Custom/ContentMaker/Samples/Models/ArticleContent.cs)

## Template Descriptor Attribute (TemplateDescriptor)
The template descriptor attribute is used to decorate user controls which are tied to models using the ContentDescriptor attribute as noted above.The templates using this attribute are used with the WSOL:Renderer control to allow for truly dynamic content rendering based upon the content items given to the renderer.

All templates must derive from the ControlBase<T> base class, where T is the model class defined by the content descriptor.

The template descriptor has the following properties:

1. **Path** - the required string path of the user control.
2. **Default** - boolean to determine if this user control is the default view for this item.
3. **Tags** - a string[] (array) that lists which tags correspond to this view, such as ListView or MobileView. When the WSOL:Renderer is given matching tags, it will use those instead of the defaults. The more matches of tags make the template rank higher.
4. **RequireTags** - boolean to determine if tags must be specified by the WSOL:Renderer before the template gets considered for use.

**Important:** Any changes to the template attribute on a web site (not web application), requires the site to restart. A quick way to force this is adding a white space character at the end of a line in the web.config file and saving.

Below is an example usage of the TemplateDescriptorAttribute:

```
[TemplateDescriptor(Path = "~/Views/BlogEntry/Default.ascx", Default = true, RequireTags = false)]
public partial class BlogEntry_Default : ControlBase<WSOL.Custom.Models.BlogEntryContent>
{    

}

```

The ascx file can then access **CurrentData.ModelProperty** for simple object property access.

[Template examples](https://github.com/bmcdavid/ektroncms-content-maker/tree/master/WSOL.EktronCms.ContentMaker.Samples/Views/ArticleContent)