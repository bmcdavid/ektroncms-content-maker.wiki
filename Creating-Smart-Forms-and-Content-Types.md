## Smart Forms

Ektron smart forms will be created the same as normal, but please keep in mind the simpler the structure the simpler the XSD and resulting content type. Areas to watch out for include repeatable groups with sub repeatable items, they can cause unnecessary logic when building out your model.

## Content Types

Content Types are generated from the XSD that can be found when editing a smart form definition in design view. Tools such as [XSD.exe](setup-xsd-exe) or [XSD2Code](https://xsd2code.codeplex.com/) make it simple for creating classes from the XSD files.

**Tip:** When using a resource selector in a smart form, change its type to **xs:long** in the XSD file instead of its default value to avoid another layer to retrieve the ID value of the item.

**Tip:** Save the XSD file as part of the project and keep in in sync with the version control system.