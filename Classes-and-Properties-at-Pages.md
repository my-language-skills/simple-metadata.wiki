In Pages, we use the main class WebPage for the description of the pages. It can be specified by the subclasses of WebPage.

They can be selected at Page settings page.

Simple Metadata will use the available properties from the selected class and inherits the available properties from both parent types (Thing and CreativeWork)

After the activation of Pages Types at [site settings](/doc-settings-site.md), pages uses WebPage or child Types related Properties. At [Page Type box](/doc/doc-conf-page.md), WebPage can be change and to use one of the child types.


## Classes properties

The [WebPage](https://schema.org/WebPage "https://schema.org/WebPage") can be identified by the following three schema.org properties:

| ID  | From    | Property               | Description                                                                                               |
| --- | ------- | ---------------------- |---------------------------------------------------------------------------------------------------------- |
| A19 | WP-Core | **lastReviewed**       | Date on which the content on this web page was last reviewed for accuracy and/or completeness.            |
| A20 | WP-Core | **reviewebBy**         | People or organizations that have reviewed the content on this web page for accuracy and/or completeness. |
| A28 | WP-Core | **primaryImageOfPage** | Indicates the main image on the page.                                                                     |

primaryImageOfPage

WebPage is a parent class and it can be specified by the most important subclasses:

* [AboutPage](https://schema.org/AboutPage "https://schema.org/AboutPage") class inherits the available properties from WebPage.

* [CheckoutPage](https://schema.org/CheckoutPage "https://schema.org/CheckoutPage") class inherits the available properties from WebPage.

* [CollectionPage](https://schema.org/CollectionPage "https://schema.org/CollectionPage") class inherits the available properties from WebPage.

* [ImageGallery](https://schema.org/ImageGallery "https://schema.org/ImageGallery") class inherits the available properties from WebPage.

* [VideoGallery](https://schema.org/VideoGallery "https://schema.org/VideoGallery") class inherits the available properties from WebPage.

* [ContactPage](https://schema.org/ContactPage "https://schema.org/ContactPage") class inherits the available properties from WebPage.

* [FAQPage](https://schema.org/FAQPage "https://schema.org/FAQPage") class inherits the available properties from WebPage.

* [ItemPage](https://schema.org/ItemPage "https://schema.org/ItemPage") class inherits the available properties from WebPage.

* [MedicalWebPage](https://schema.org/MedicalWebPage "https://schema.org/MedicalWebPage") class inherits the available properties from WebPage.

* [ProfilePage](https://schema.org/ProfilePage "https://schema.org/ProfilePage") class inherits the available properties from WebPage.

* [QAPage](https://schema.org/QAPage "https://schema.org/QAPage") class inherits the available properties from WebPage.

* [SearchResultsPage](https://schema.org/SearchResultsPage "https://schema.org/SearchResultsPage") class inherits the available properties from WebPage.

## Creative Work properties

The available properties from [Creative Work](https://schema.org/CreativeWork "https://schema.org/CreativeWork") class are:


| ID  | From    | Property               | Description                             |
| --- | ------- | ---------------------- | --------------------------------------- |
| A4  | WP-Core | **headline**           | Title of the Page.                      |
| A18 | WP-Core | **publisher**          | T--                                     |
| A22 | WP-Core | **author**             | The author of this Page.                |
| A23 | WP-Core | **Author** last editor | The last user that modify this Page.    |
| A24 | WP-Core | **dateCreated**        | The date on which the Page was created. |
| A25 | WP-Core | **datePublished**      |
| A26 | WP-Core | **dateModified**       | Date of first Page.                     |
| A29 | WP-Core | **thumbnailUrl***      | A thumbnail image relevant to the Page. |
| --- | --      |                        |

*(if thumbnailUrl do not exist, gravatar administraor images is taken.)*

The available properties from [Thing](https://schema.org/Thing "https://schema.org/Thing") class are:

| ID | From    | Property | Description |
| -- | ------- | -------- | ----------- |
| -- | WP-Core | --       | --          |

image