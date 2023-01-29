# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

This E-commerce API is designed to be a part of a larger e-commerce platform that provides the functionality for an online store. The API sits at the core of the platform and exposes the main functionality for managing and retrieving information about products, reviews, categories and users.

Products can be viewed by any user but only users with the role of a seller can add, update or delete their own products. Categories can include multiple products and they can also only be manipulated by admin users. Also, products can include mutliple reviews for said product. Any registered user can create a review for a product but they can only update or delete their own reviews.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

The main concepts of the E-commerce API are products, reviews, categories, and users.

Products are the main focus of the API, representing the items that are being sold on the e-commerce platform. Each product has an ID, a name, images, reviews, a category, a rating, a price, and a description. The images and description fields provide additional information about the product that can be used to display it on a website or in an application.

Reviews are used to gauge the quality of a product. A review has an ID, product ID, rating and a description. Each product can have multiple reviews.

Categories are used to group products together. Each category has an ID, a name and an image. Products can be associated with multiple categories, allowing users to browse and filter products by category.

Users are the individuals who interact with the e-commerce platform. Each user has an ID, a name, password, email, role and avatar. The role field defines the user's level of access to the API's resources, while the avatar field is used to store a user's profile picture.

The relation between products and categories is many to many as one product can belong to multiple categories and one category can contain multiple products. The relation between products and reviews is one to many where one product can have multiple reviews but a review can only belong to one product. On the other hand, the relation between users and products is many to one, where a user can have multiple products but a product can only have one user. And the relation between users and reviews is also one to many since a user can have multiple reviews but a review can only belong to one user.

### Diagram

![E-commerce API Diagram](./E-commerce_api_diagram.png "E-commerce API Diagram")

---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

A client that could use the E-commerce API is an e-commerce website. The website would provide users with the ability to browse products, view product details, read reviews, add items to a shopping cart, and complete purchases. The website would use the E-commerce API to retrieve information about products, categories, reviews and users, and to create, update, and delete products, categories, reviews and users.

For example, when a user navigates to the website, the website would use the E-commerce API to retrieve a list of products and categories to display on the home screen. The user could then browse through the products and select one to view more details. The application would use the E-commerce API to retrieve the details of the selected product, including its images, description, pricing information, and reviews. The user can read reviews written by other customers to get a sense of the product quality. The user could then add the product to their shopping cart and complete the purchase using the E-commerce API.

On the other hand, one service that could use the E-commerce API is a recommendation service. The service would analyze user behavior and purchase history and use this information to provide personalized product recommendations to users. The service would use the E-commerce API to retrieve information about products and users and to update user information.

## Related work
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



- Example API: [Fake Store API](https://fakeapi.platzi.com/en/rest/introduction)
- Type: CRUD REST
- Example Client: [Client](https://taupe-licorice-d2417e.netlify.app/products)

This selection is best for the type of API we want to build since CRUD related functionality is essential for e-commerce clients.

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 