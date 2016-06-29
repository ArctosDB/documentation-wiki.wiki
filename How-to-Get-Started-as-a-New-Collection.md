![](https://github.com/ArctosDB/documentation-wiki/blob/master/tutorial_images/arctoscolorbanner.png)

If you are joining Arctos, welcome! 

There are several steps that need to happen before you can actually do anything in Arctos. These involve registering your institution and collection(s) in the Global Registry of Biological Repositories (GRBIO), and creating the new institution/collection(s) in Arctos.

**_All of this assumes that you have already completed the [initial questionnaire](http://form.jotform.us/form/23446995137161), been in contact with Arctos about joining, and have a signed Memorandum of Understanding between your institution and Arctos._**

### Registering your Institution/Collection(s) at GRBIO

GRBio ([http://grbio.org](http://grbio.org)) is an online registry of biological collections in natural history museums, herbaria, and other biorepositories. In addition to providing descriptions about collections, this registry is a central source for standardized collection metadata including contacts, addresses, and Darwin Core identifiers for institutions (institutionCode) and collections (collectionCode). To register your collections, follow these steps:

**Register Your Institution:**
* Go to http://grbio.org/node/add/register-biorepository
* Enter the institutional information in the fields provided (just a few fields are required, but enter as much information as possible including the institutional URL(s) and a description about the institution).
* You are required to enter an InstitutionCode here, which must be globally unique and should be a short alphabetic code (preferably four characters or less, numbers and special characters are not allowed); InstitutionCode will be used for Arctos, VertNet, iDigBio, GBIF, and other Darwin Core-based biodiversity portals.
* You must enter a primary contact for the institution; if the contact doesn't yet exist in the GRBIO registery, you will need to register him/her (see next section).
* Hit the "Save" button.

**Register Staff Members:** 
* Go to http://grbio.org/node/add/register-staff-member
* Enter the person's information in the fields provided (just a few fields are required, but enter as much information as possible)
* Hit the "Save" button

**Register Your Institutional Collection(s):**
* Go to http://grbio.org/node/add/register-institution-collection
* Enter as much information as possible about the collection that you are registering, including URLs and a description about the specific collection.
* You are required to enter a CollectionCode here, which must be unique within the institution. Collection codes should follow those for other similar types of collections in Arctos (e.g., 'Bird' for bird collections). View a list of [existing collection codes in Arctos](http://arctos.database.museum/info/ctDocumentation.cfm?table=ctcollection_cde).
* Each unique collection within an institution must be registered separately; once you register the first collection, hit "Save" and then repeat with each collection.

### Adding Your Institution and Collection(s) to Arctos

* Once you have registered with GRBIO, the next step is to create the institutional and collection records in Arctos. The Arctos programmer or database administrator will take care of this for you.

* After your collections are added to Arctos, you will need to add metadata about each collection in Arctos. The Manage Collection form in Arctos allows new or existing collections to create/edit metadata about their collection (except for some field values that are set when the collection is created). Users will need to have Manage_Collection permission for that collection in order to do this. 

* Access this form through the following steps in the Arctos dropdown menu: Manage Data ---> Metadata ---> Manage Collection ---> Find Collection.

* **Description:** Enter a description for the collection. This information should be sufficiently detailed that it provides a user with information about the size and scope of the collection, as well as any special holdings. The Arctos description should match the collection description in the [GRBIO](http://grbio.org) registry of the collection.

* **Citation:** This should indicate how the collection should be cited. It may include the specific collection, or just the institution. For example, "Museum of Vertebrate Zoology (MVZ), University of California, Berkeley" or "Bird Collection of the Museum of Vertebrate Zoology (MVZ), University of California, Berkeley."

* **Web Link:** A direct link to the web site for the collection (or institution if the collection itself doesn't have a separate web site).

* **Link Text:** The text that is linked to the list of institutional collections through the [Arctos collections portal](http://arctos.database.museum/home.cfm) (e.g., MVZ Collections).

* **Loan Policy URL:** A direct link to the loan policy for that collection or institution (if one exists).

* **Catnum Format:** A dropdown that specifies the format of catalog numbers for the collection. NOTE: Catalog numbers in integer format are preferred for ease of data discovery. There are three options:

 * integer
 * prefix-integer-suffix
 * string

* **License:** A dropdown that contains options for licensing _data_ (not media) from that collection. Choices included Creative Commons licenses or specific institutional "licenses" that describe authorized uses of the data. Any data published to GBIF must have a [Creative Commons](http://creativecommons.org) license, which is machine-readable and downloaded with every record. The same license chosen for Arctos data is used when publishing records to data aggregators. For guidance on licensing data, read the [VertNet Guide to Copyright and Licenses for Data Publication](http://vertnet.org/resources/datalicensingguide.html).

* **Taxonomy Source:** A dropdown list for the source of the taxonomic classification used for the collection (default is Arctos).

* **Contacts:** Anyone who is a contact for the collection must first be entered into Arctos as an agent, with a valid email address (see "[How to Create Agents](https://github.com/ArctosDB/documentation-wiki/wiki/How-to-Create-Agents)"). Add the name of each person who is a contact for the collection: type their last name and hit the tab key to bring up the list of agents with that name, then select the correct agent. For each contact, specify their role through the dropdown:

 * data quality (for questions about data, 'bad data' submissions, annotations, etc.)
 * loan request (for loan requests and notifications about overdue loans)
 * technical support (if the collection has a person who can help with technical issues such as programming)

* **Header Options:** Collections may customize the header that appears at the top of a collection record or when searching a collection portal. Options for customization include color, image, text, and URL.




