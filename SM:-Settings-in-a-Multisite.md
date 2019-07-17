Simple Metadata will create a settings page in the Multisite Dashboard at settings >> metadata.

The super-administrator can activate the descriptions (from SM or the add-ons) in Home pages and public post types.

The super-administrator can use different options with the properties: 
* Disable: will deactivate the proprerty in public post types (also allow the deletion of the content of the property in all the sub-sites).
  * By disabling the option, home pages will be able to drescribe the site.
* Local value: will give control of the property to the site-administrator.
* Share: will use the multisite data in all the sub-sites. Site-administrators can change that value.
* Freeze: will force the use of the multisite data in all the sub-sites.


* Settings
	* [Site settings](/doc/doc-settings-site.md)
* Configuration
	* [Site configuration](/doc/doc-conf-site.md)


# Multisite settings


## Configuration:

Simple metadata allow to choose wich class aply in all the home pages (Blog, WebSite, Book or Course ).

If the purpose of the installation is to create just second languages educational resources, you can activate and the descriptions would be specifical for languages.


***


Also is possible to select which properties from any site-meta (book info in pressbooks) can be used in all the public post types (Post, Pages, CPTs) from their respective site.

By disabled, the selected field  is hide in page,post ect; but the information are in the database. If you disabled you have the posibility to delete all informations saved in the database ( multisite : delete all in each sites for the field ; single site : delete all info for the field for the site.

By local value, the value is printed from the site-meta, of the site; but in multisite, local value means that the choice it's not freeze for single site

By sharing, the value created in site-meta would be the default value in a new post (if the option is selected after a post is created, the value would be share just if the selected field is empty). By freezing, the values would be block and just sites administrators can write the values in the fields which will be share across the full post created or future created post of the installation.





![settings mu](/doc/images/settings-mu.png)