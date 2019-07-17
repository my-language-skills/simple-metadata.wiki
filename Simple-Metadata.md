Simple Metadata create the metadata from WordPress core fields.

* Home page will use from Blog and WebSite class: **inLanguage**, **name**, **description** & **URL** properties

* Page related content will use from WebPage class: **lastReviewed**, **author**, **dateCreated**, **datePublished**, **editor**, **headline** and **thumbnailUrl** properties

* Post related content will use from Article class and subclasses: **articleBody**, **articleSection**, **wordCount**, **author**, **dateCreated**, **dateModified**, **datePublished**, **editor**, **headline**, **keywords**, **logo**, **publisher**, **thumbnailUrl** and **image** properties.

That metadata works without the requeriment of interaction of the autors with the plugin. If more metadata is required, you must install an extension with the specifical required metadata. And to fill the new fields created by the extensions.