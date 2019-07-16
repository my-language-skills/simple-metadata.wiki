Simple Metadata will use the available properties from the selected class and inherits the available properties from both parent types (Thing and CreativeWork)

## Classes properties

In Home Page, we can use Blog or WebSite class (book in a PB installation). They can be selected at [Site settings page]().

* **Blog**: No properties from [Blog](https://schema.org/Blog "https://schema.org/Blog") class are used.

* **WebSite**: No properties from [WebSite](https://schema.org/WebSite "https://schema.org/WebSite") class are used.

### Creative Work properties

The available properties from [Creative Work](https://schema.org/CreativeWork "https://schema.org/CreativeWork") class are:

| ID   | From    | Property | Description               |
| --   | ------- | -------- | ------------------------- |
| A6-0 | WP-Core | language | The language of the site. |
| --   | --      | --       | --                        |

### Thing properties

The available properties from [Thing](https://schema.org/Thing "https://schema.org/Thing") class are:

| ID  | From    | Property | Description                       |
| --- | ------- | -------- | --------------------------------- |
| A2  | WP Core | name     | Site name.                        |
| A7  | WP-Core | about    | What the site is about (Tagline). |
| A34 | WP-Core | URL      | URL of the site.                  |
| --  | --      | --       | --                                |

## PressBooks users
In PressBooks installation, Blog and WebSite classes are not available. PressBooks uses **book** class with Creative Work properties. Not changes are possible.