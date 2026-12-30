# ColdFusion web development exercises

UMass Lowell · INFO 2480 · Website Database Implementation

This collection of course examples and assignments follows book data from an HTML form into CFML data structures and database queries. The [bookstore project](https://github.com/sambid-maharjan/uml_info_2480_061) brings these topics together in a catalog editor.

## Code guide

| Topic | Source | What to look for |
| --- | --- | --- |
| HTML and Bootstrap | [Book entry](./learnCF/myForm.cfm) | ISBN-13, title and publication year fields in a POST form. |
| Data modeling | [Book, author and publisher](./learnCF/MyObjects.cfm) | How CFML structures group related attributes. |
| Reusable functions | [Form](./learnCF/component.cfm) and [component](./learnCF/myComponent.cfc) | How the view delegates a calculation to a function with three numeric parameters. |
| SQL | [Query component](./5-queries/query1.cfc) | Dan Card’s course example retrieves books in title order. |

## Local review

The source files can be read directly on GitHub. Rendering the templates requires a CFML server. Query exercises additionally need a configured local datasource with matching tables. Use synthetic records. The course environment and database are not included.

For a small component check, call `multiplyThreeNumbers` with 2, 3 and 4. The expected result is 24.
