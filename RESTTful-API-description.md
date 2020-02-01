# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

In this Chapter you must describe JUST the RESTful API, NOT THE CLIENT. Remember that client and Web API should be totally decoupled.

<h3>Chapter GOALS:</h3>
<ol>
<li> Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API will be used in the project</li>
</ol>
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 7.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 7.5 points after completing this Chapter. More detailed evaluation is provided after each heading.
</bloquote>

</details>

---

# RESTful API description
## Overview
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the Web API briefly and comment which is the main functionality that it exposes to clients. Focus in the Web API not in the application which is using this API. Take into account that in the end, a WEB API is an encapsualted functionality as well as the interface to access that functionality. This section CANNOT include a description of an application or client that uses the API.  

Justify also why you want to implement this API. Comment why a developer would like to integrate this API into their application. Try to "sell" the API to your potential customers.

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] Clients using this service may implement applications similar to [...]“</em>


Remember: The general description IS NOT just a description of the functionality. Try to market your API to potential customers.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.75 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>1.75 points in this section</strong>
<ul>
<li>The description is clearly written and explains what the API is for: <strong>0.5</strong></li>
<li>The description includes a clear justification of why this project is useful. Why do you want to build this API:</li> <strong>0.5</strong>
<li>The description describes an API - not an application or client: <strong>0.75</strong>
<ul>
<li>This means that the description is written in terms of the functionality it makes available for clients, and internal working of the API</li>
<li> <em>tip</em>: don't think about human users when writing the description - think about machines </li>
</ul>
</li>
</ul>
</bloquote>

</details>

---

:pencil2:

The library circulation system API (a catchier name is still needed) offers multiple functionalities to access and manipulate a library database consisting of the library catalogue and the library patrons. A bibliographic record is created for all titles in the library catalogue, and under each record there can be multiple items (copies) of the title. A non-authenticated user can only use the API to search for records and see their status. An authenticated user (a patron) can create hold requests on items that are already loaned out so the patron having the item can no longer renew it. An authorised user (a librarian) can loan out books for the patrons, and also search the database for patrons and modify their statuses and informations and manipulate their records etc.

In theory, the API consist of two sides that work in close connection with each other. Bibliographic services are responsible for handling searching the catalogue as well as cataloguing (creating new bibliographic records and items connected to them) while patron services handles the creation of loans and hold requests etc. as well as managing all the patron information.

Using this API you can basically run a small library, be it an elementary school library or a home library. You can implement a search client that can be used by patrons and using the API you can manage to whom the items are loaned out and how long they have been loaned out and when they should be returned.


## Main concepts and relations
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users. This section will be used in Deadline 3 to generate the list of resources. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows easily the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>1.5 points:</strong>
<ul>
<li>Concepts are named and described: <strong>0.5</strong></li>
<li>Relations among concepts is clear: <strong>0.5</strong></li>
<li>A diagram that shows relations between concepts is provided: <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2:

Main concepts in the API are bibliographic records and patrons. The records contain all the information of a certain title (book, movie, CD, video game etc.). A record may contain 0 or more items (physical copies of the record).

A patron is a normal user of the library. A patron may have 0 or more loans, which is a concept where the physical possession of the item is transferred to the patron. A loan includes information such as the loan date, due date, is renewing possible and how many times the item has been renewed.

If all the items of a certain record are on loan, a patron can create a hold request, which means that all the patrons that have an item of the record on loan are unable to renew them, and when an item is returned to the library, it is put on hold for the patron to come and pick up from the library. Once the item has been returned to the library, the hold request is considered fulfilled and the other patrons that have an item of the same record on loan can again renew the items.

Each patron has some basic information, their list of current loans, a loan history, a list of current hold requests and a list of late fees and their debt total. If the debt is over a certain threshold, the user is put on suspension and they cannot borrow more items or renew their current loans.

The diagram below explains the relationships between Patrons, Bibliographic records, Items, Loans and Hold requests:

![Untitled Diagram (2)](https://user-images.githubusercontent.com/29980767/73599299-8a651c00-454a-11ea-91fe-dc6b0f144aef.png)




## API uses
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least two clients that could use your Web API. You must explain here which is the functionality provided by the client, and how use the Web API to implement this functionality.
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.75 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>1.75 points</strong>
<ul>
<li>The client descriptions are written clearly and explain what they are for: <strong>0.75</strong></li>
<li>Descriptions outline what parts of the API each client uses, and how: <strong>0.5</strong></li>
<li>At least two more examples of clients are provided (1-2 sentences per client):<strong>0.5</strong></li>
</ul>

</bloquote>

</details>

---



:pencil2:

My two main client ideas are:

1. **Web interface for patrons**

The web interface would be accessible through the library website. Without logging in, a patron could search the catalogue to find interesting records and if the corresponding items are available, and if not, when their due dates are. By logging in, the patron could then make hold requests for the items, view and renew their current loans, update their personal information and pay their late fees. Before logging in, this client would only utilise the bibliographic service side of the API – searching for records and their items. After logging in, however, the patron services would also be required – viewing and creating hold requests etc.

2. **A standalone "master" desktop software for the librarian** 

This desktop application could be used for all possible library use cases: add new patrons, add new items, update patron or item information, give out items, return items, register late fees (paid in cash), and freely manipulate whatever data there is in the database. This application would mainly rely on the patron services side of the API (performing actions related to circulating the items within the patrons, with the main cataloguing etc. being done using a different, more dedicated client), but would allow access to all sides of the API, in case the librarian needs it.

Some additional client ideas include:

3. A search interface for a computer search station inside the library. Cannot be used for anything else but searching the database for items. Lists the items, gives their statuses, locations, possible due dates etc.

4. A mobile app port of the web interface for patrons. Allows searching for items, reserving items, renewing loans, updating personal information, paying late fees etc. If location info could be used for guiding the patron to the correct location, that would be awesome, but indoor location services of modern smartphones don't seem to be accurate enough yet.



## Related work
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>2.5 points</strong> in this secton:
<ul>
<li>The selected API is similar or related to the project topic: <strong>0.5</strong></li>
<li>The API classified correctly, and is described in terms of offered functionality: <strong>1.0</strong></li>
<li>An example of a client that uses this API is provided, explaining briefly what it does: <strong>0.5</strong></li>
<li>An additional API is provided <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2:

There are multiple public APIs for accessing the catalogue of a library (e.g. Finna API of the Finnish National Library (https://www.kiwi.fi/pages/viewpage.action?pageId=53839221) or the Library of Congress API (https://libraryofcongress.github.io/data-exploration/index.html)) but naturally they only allow searching for bibliographical information, while the patron information and services are provided through some other API or service that is not public information. 

A company called Ex Libris is a provider of widely-used library management systems such as Voyager and their product range includes APIs for libraries to use in designing their systems and user interfaces: https://developers.exlibrisgroup.com/voyager/apis/RESTfulWebServices/ This API can be used e.g. to implement a website user interface or a mobile app for the patrons to manage their loans and debts and information in general.

The Ex Libris APIs are interesting and relevant in that they can handle both patron services and bibliographic services. On the patron services side, they allow searching for patrons, accessing and editing patron information, viewing and modifying their circulation actions etc. On the bibliographic services side, it is possible to search for bibliographic records and their matching items, view and edit their statuses and holdings, create and edit hold, recall and callslip requests for certain patrons for certain records etc.

The APIs are described by Ex Libris as RESTful and that actually seems to be true. There is a bunch of different resources from "basic items" to more complex ones such as "patron requests by title" and they all have their unique URIs; the resources can be accessed and modified with HTTP methods GET, POST, PUT and DELETE; and most importantly, they seem to use hypermedia (as far as I understand hypermedia, not 100% sure about that yet). If you search a patron, in the returned XML file there are links to that patron's Patron Information and Circulation Actions, from where there are links to his current loans and holdings etc. And the same thing is also true on the bibliographic side: if you search a bibliographic record, there are links to its items and to making a hold request etc.




## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| All | Panu Mölsä | 8 h| 