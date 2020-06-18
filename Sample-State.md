```javascript
{
  entities: {
    users: {
      10: {
        id: 10,
        name: "Sheava",
        email: "sheavad@gmail.com",
      },
      11: {
        id: 11,
        name: "Bob",
        email: "bobby@gmail.com",
      },
    },
    items: {
      1: {
        id: 1,
        title: "The Persistence of Memory",
        artist: "Salvador Dali",
        year: "1931",
        description: "Oil on canvas.",
        style: "Surrealism",
        type: "painting",
        price: 550.00,
        sellerId: 10,
      },
      2: {
        id: 2,
        title: "The Mona Lisa",
        artist: "Leonardo Da Vinci",
        year: "1503",
        description: "Oil on poplar panel.",
        style: "Renaissance",
        type: "painting",
        price: 850.00,
        sellerId: 10,
      },
      3: {
        id: 3,
        title: "Les Demoiselles d'Avignon",
        artist: "Pablo Picasso",
        year: "1907",
        description: "Oil on canvas.",
        style: "Cubism",
        type: "painting",
        price: 1,200.00,
        sellerId: 11,
      },
    },
    reviews: {
      4: {
        id: 4,
        rating: 5,
        body: "A truly inspiring piece.",
        user_id: 11,
        item_id: 1,       
      },
      5: {
        id: 5,
        rating: 4,
        body: "Very beautiful, hung it on my wall. However, the paint was chipped off on the corner a little.",
        user_id: 11,
        item_id: 2,
      },
      6: {
        id: 6,
        rating: 3,
        body: "Beautiful in theory, but way too overpriced. Would not buy again.",
        user_id: 10,
        item_id: 3,
      },
    },
    shopping_cart: {
      20: {
        id: 20,
        user_id: 10,
        item_id: 3,
      },
      22: {
        id: 22,
        user_id: 11,
        item_id: 1,
      },
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password"],
    rating: ["Review needs a rating."],
    titleForm: ["Title cannot be left blank."],
    descriptionForm: ["Description cannot be left blank."],
    priceMinimum: ["Item must have a price equal to or greater than $00.01."],
  },
  session: { currentUserId: 10 }
}
```