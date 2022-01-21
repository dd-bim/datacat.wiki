## Catalog editing via GraphiQL interface

### Queries

**Example: Query classes**
The output includes all classes named "Lighting" including their parameters specified in _nodes {}_.

````
{
    findSubjects(input: {query: "lighting"}) {
        nodes {
            id
            createdBy
        }
    }
}
````

**Example: Query sizes**
If no value is passed to the query in the _query_ parameter, all catalog elements of type _size_, including the parameters specified in _nodes {}_, are output. 

````
{
    findMeasures(input: {query: ""}) {
        nodes {
            name
            createdBy
        }
    }
}
````

**Example: Query the hierarchy**

Output of the entire hierarchy possible. Filtering by ID, keywords or node type can be performed.
````
{
    hierarchy(input: {rootNodeFilter: {catalogEntryTypeIn: Subject}}) {
        nodes {
          	name
          	description
        }
    }
}
````

In the GraphiQL interface these further queries are possible:
| query | return |
| ------------- | ------------- |
| hierarchy | Hierarchy |
| findTags | Keywords |
| findExternalDocuments | reference documents |
| findBags | Subject Models |
| findAssignsPropertyWithValues | Groups |
| findSubjects | Classes |
| findNests | Feature Groups |
| findProperties | Characteristics |
| findMeasures | Quantities |
| findUnits | Units |
| findValues | Values |
| findAccounts | Users (see [here](https://github.com/dd-bim/datacat/wiki/First-steps-with-datacat:-Admin)) |

The following parameters (nodes) are possible with these queries:
| parameters | return |
| ------------- | ------------- |
| id | Unique ID of the node |
| name | Name of the node |
| description | Description of the node |
| tags {name, id} | Keywords of the node (here: name and ID of the keyword) |
| names {language(displayLanguage)} | Available languages of the node |
| created | Creation date |
| createdBy | Name of the creator |
| lastModified | Date of last modification |
| lastModifiedBy | Name of the last editor |
| versionId | Version ID |
| versionDate | Date of version |
| recordType | Node type |
| __typename | Node type (according to ISO 12006-3) |

***

### Insert

**Create a new class** 

````
mutation {
  createCatalogEntry(input: {
    catalogEntryType: Subject
    properties: {
      id: 1234
      version: {
        versionId: "1.0" 
        versionDate: "13.12.2021"
      }
      names: {
        id: 123
        languageTag: "en"
        value: "New class"
      }
    }
    tags: 234763214
  }) {
    catalogEntry{__typename}
  }
}
````

More GraphiQL commands are inside the _Docs_ which can be found right above the output window of the GraphiQL interface!

***

### Changes

**Update a name**
````
mutation {
  updateName(input: {
    catalogEntryId: 67574
    name: {
      translationId: 123
      value: "New name"
    }
  }) {
    catalogEntry{__typename}
  }
}
````

More GraphiQL commands are inside the _Docs_ which can be found right above the output window of the GraphiQL interface!

### Check routines
(not implemented yet)

To ensure catalog consistency, the check routines are available via the _Check_ tab in the menu. They include the following queries:

| Query | Check for |
| ------------- | ------------- |
| FindBagWithoutGroupOrSubject | Subject models without associated group or class |
| FindSubjectWithoutProp | Classes without associated features or feature groups |
| FindPropGroupWithoutProp | Feature groups without associated features |
| FindPropWithoutSubjectOrPropGroup | Characteristics without associated classes or characteristic group |
| FindMeasureWithoutProp | Measures without Characteristic |
| FindUnitWithoutMeasure | Units without Size |
| FindValueWithoutMeasure | Values without Units |
| FindMultipleIDs | ID Duplicates |
| FindMultipleNames | Name Duplicates |
| FindMissingDescription | Missing Description |
| FindMissingEnglishDescription | Missing English Description |
| FindMissingEnglishName | Missing English Name |

**Example: FindMultipleNames**

The parameters for the output can be found in the table in the upper paragraph _Queries_.
````
{
    FindMultipleNames(input: {rootNodeFilter: {}}) {
        nodes {
          	name
          	id
          	description
        }
    }
}
````

## Further development
This part refers to working with a local datacat instance for development. Prerequisite is the successful completion of the [Guide to local installation of datacat](https://github.com/dd-bim/datacat/wiki/Guide-to-the-local-installation-of-datacat).

### Frontend

The frontend, in the form of the [datacat editor](https://github.com/dd-bim/datacat-editor) is based on the JavaScript framework React. Therefore, changes to the frontend are displayed directly in the browser after saving the customized file. 

### Backend
The backend is completely based on Java. It is recommended to make changes to the code using a source code editor, such as Visual Studio Code. Unlike JavaScript, in order for the changes to be visible via the browser, it is necessary to completely restart the corresponding Docker container. If only the backend itself is edited, it is necessary to delete the _datacat_ container and remove the _datacat_api_ image. Deleting the container can be done using the command:

``$ docker compose down``

If the image _datacat_api_ was deleted manually, the container "datacat" can be restarted via the command:

``$ docker-compose up -d``

The _db_ and _mail_ containers do not usually affect further development. _mail_ is used to manage email traffic for new user registration. This process is not functional in the local datacat environment. The _db_ container concerns the database and will be dealt with in this [tutorial](https://github.com/dd-bim/datacat/wiki/Data-exchange-between-datacat-instances).