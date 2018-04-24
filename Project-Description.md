Project Description

1.Problem Statement

According to a recent survey, more than half (62%) of US consumers with Internet access now shop online at least once a month. As online shopping becomes more and more popular, fake online reviews now has become a problem for online-shoppers. It is not easy for shoppers to detect fake reviews as they can't physically try the product. A website with real, helpful reviews will greatly improve people's online shopping experience.

2.Proposed Solution

RateTheProduct is an online reviewing application that provides a platform to share reviews for online-shoppers who are unhappy with the lack of detailed reviews about products and the existence of fake reviews on some online shopping websites. This website is a review-only website and it has no connection with any online retailers, thus the fake reviews made by retailers will be avoided. Also for the same reason, the reviews published on our website will be only related to the products. Our users will not be bothered by reviews that complain about shipping experience and so on. 

We also provide social interaction in this application. The reviewers in our app can follow influencers who make helpful reviews.

Our project uses two 3rd party APIs: Flickr API and Walmart Open API. The previous one is used to help users upload their profile photos. And the second one provides millions of thousands of products information for users to search.

3.Potential Users

Our website targets the users who are used to search the products and reviews online before shopping. And also, it is a good platform for the people who are eager to be influential by providing high quality reviews for products.

4.Domain Object

Our project contains three domain objects: User, Product, Review.

-User: User model contains personal information about users. We use a field 'type' to differentiate user’s role. There are 4 types of user: Admin, Business User, Reviewer, and Observer.
 
-Product: Products have a foreign key to the Business User who created them. The Product model contains information about a product like product name, brand, price, reviews. 
 
-Review: Reviews have a foreign key to the Reviewer who created them, and another foreign key to the Product. It contains summary, rating, and content.
 

5.User role

We have 4 roles in this application: Admin, Business User, Reviewer, and Observer.

Admin: Admin is the administrator of the website. They can view all users that exist in the database. Admin can delete any users and any reviews.

Business User: Business Users are the providers of products. They can post and edit their products. (Note that the Business User is not a retailer, there is no way for Business User to provide a link to any retailer website)

Reviewer: Reviewers are the main target users of our application. They can create reviews of products and follow other reviewers who make helpful reviews. Note that reviewers can't make multiple reviews to the same product.

Observer: Observers are users who pay close attention to certain products. They can add products to their favorite list. When there are new reviews added to those products, they will see update notification in their profile.

