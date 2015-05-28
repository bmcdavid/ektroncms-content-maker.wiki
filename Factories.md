The following factories are available for the content maker in the **WSOL.EktronCms.ContentMaker** namespace:

1. **ContentFactory** - used to convert IContent and Ektron.Cms.ContentData objects
2. **SettingsFactory** - used to get instances of SiteSettings and FolderSettings models that implement the **ISettings** interface.
3. **NavigationFactory** - used to get navigation objects to create site menus. Uses INavigationResolver interfaces to perform actions such as set selected state, or toggle visibility based on CMS permission.
4. **GlossaryFactory** - used to translate glossary key text across languages. Also enables CMS editors to change static text throughout the site.
5. **FrameworkFactory** - used to get instances of Framework API managers, access language Ids, current user Id, and certain web.config values. 

**Tip:** Always use the FrameworkFactory to get CMS Managers to allow the site to perform in either 2 tier and 3 tier Ektron implementations. Creating managers outside of the framework will require extra authentication steps the FrameworkFactory provides behind the scenes.