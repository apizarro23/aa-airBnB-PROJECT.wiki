Welcome to the aa-airBnB-PROJECT wiki!

***

# **DATABASE SCHEMA WITH RELATIONSHIPS**

<img width="1112" alt="Screen Shot 2022-07-22 at 7 20 18 PM" src="https://user-images.githubusercontent.com/61199533/180579883-f5c4d5a1-5515-4719-8868-b6c88013a6e2.png">

***

# **FEATURE LIST**
* SPOTS
* REVIEWS

## **POTENTIAL ADDITIONAL FEATURES**
* IMAGES
* BOOKINGS

***

# **PSEUDOCODE OF YOUR REDUX STATE SHAPE**
`store = {
    session: {},
    properties: {
        propertyId: {
            propertyData,
            reviews:{
                reviewId: {
                        reviewData,
                        user: {userData for who reviewed}
                    }
            },
            images: {normalizedImageData}
        },
        optionalOrderedList: []
    },
    reviews: {
        reviewId: {
            reviewData,
            user: {userData of user that reviewed}.
            property: {propertyData for the review}
        },
        optionalOrderedList: []
    }
}`


