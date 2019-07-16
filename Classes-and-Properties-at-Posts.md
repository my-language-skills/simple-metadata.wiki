In Posts, we use the main class Article (chapter in a PB installation) for the description of the posts. It can be specified by the subclasses of Article.

Simple Metadata will use the available properties from the selected class and inherits the available properties from both parent types (Thing and CreativeWork)

After the activation of Post Types at [site settings](), Post uses Article or subclasses Properties for the description. At Post Type box, Article can be change and to use one of the subclasses.

Cl## asses properties

A Post can be identified by the following three [Article](https://schema.org/Article "https://schema.org/Article") properties:

| ID  | From    | Property           | Description                                                                     |
| --- | ------- | ------------------ | ------------------------------------------------------------------------------- |
| A31 | WP-Core | **articleBody**    | The actual body of the Post.                                                    |
| A32 | WP-Core | **articleSection** | Articles may belong to one or more 'categories' such as Sports, Lifestyle, etc. |
| A33 | WP-Core | **wordCount**      | The number of words in the text of the Post.                                    |

Article is a parent class and it can be specified by the most important subclasses:

* [AdvertiserContentArticle](https://schema.org/AdvertiserContentArticle "https://schema.org/AdvertiserContentArticle") class inherits the available properties from Article.

* [Report](https://schema.org/Report "https://schema.org/Report") class inherits the available properties from Article.

* [SatiricalArticle](https://schema.org/SatiricalArticle "https://schema.org/SatiricalArticle") class inherits the available properties from Article.

* [SocialMediaPosting](https://schema.org/SocialMediaPosting "https://schema.org/SocialMediaPosting") class inherits the available properties from Article.

* [BlogPosting](https://schema.org/BlogPosting "https://schema.org/BlogPosting") class inherits the available properties from Article.

* [LiveBlogPosting](https://schema.org/LiveBlogPosting "https://schema.org/LiveBlogPosting") class inherits the available properties from Article.

* [DiscussionForumPosting](https://schema.org/DiscussionForumPosting "https://schema.org/DiscussionForumPosting") class inherits the available properties from Article.

* [TechArticle](https://schema.org/TechArticle "https://schema.org/TechArticle") class inherits the available properties from Article.


## Creative Work properties

The available properties from [Creative Work](https://schema.org/CreativeWork "https://schema.org/CreativeWork") class are:

| ID  | From    | Property                    | Description                                                                                                            |
| --- | ------- | --------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| A04 | WP-Core | **headline**                | Title of the Post.                                                                                                     |
| A06 | WP-Core | **inLanguage** (NOT READY)  | The language of the post.                                                                                              |
| A10 | WP-Core | **keywords**                |	Keywords or tags used to describe this content. Multiple entries in a keywords list are typically delimited by commas. |
| A17 | WP-Core | **publisher** (logo - name) | By default the name of the domain is taken. If a SEO plugin is activated, it uses the Organization value.              |
| A21 | WP-Core | **author**                  | The author of this Post.                                                                                               |
| A23 | WP-Core | **editor**                  | The last user that modify this Post.                                                                                   |
| A24 | WP-Core | **dateCreated**             | The date on which the Post was created.                                                                                |
| A25 | WP-Core | **datePublished**           | Date of first Post.                                                                                                    |
| A26 | WP-Core | **dateModified**            | The date on which the Post was most recently modified.                                                                 |
| A29 | WP-Core | **thumbnailUrl**            | A thumbnail image relevant to the Post.                                                                                |

The available properties from [Thing](https://schema.org/Thing "https://schema.org/Thing") class are:

| ID  | From    | Property | Description                  |
| --- | ------- | -------- | ---------------------------- |
| A30  | WP-Core | **image**    | Featured image of the Post*  |

* If no Featured image in the Post, user avatar will be the Post image.


## PressBooks users

In PressBooks installation, Article and subclasses are not available. PressBooks uses [chapter](https://schema.org/Chapter) class with Creative Work properties. Not changes are possible.
