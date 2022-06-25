```

store = {
    session: {},
    business: {
        businessId: {
                businessData,
                user: { (The owner of the business)
                      id,
                      username
                }
        }
    },

    review: {
       reviewId: {
                reviewData,
                user: { (userData for that review)
                      id,
                      username
                }
                business: { (The business data for that review)
                      businessData
                }
        }
    }
}
```