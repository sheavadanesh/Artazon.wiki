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
        title: "Mochi",
        description: "The absolute cutest cat ever. She is the best.",
        category: "cat",
        price: 1,000,000.00,
        sellerId: 10,
      },
      2: {
        id: 2,
        title: "Tiger",
        description: "He is a very old, very cranky, but very cute cat. He turned 140 years old this year."
        category: "cat",
        price: 500,000.00,
        sellerId: 10,
      },
      3: {
        id: 3,
        title: "Mouse Toy",
        description: "Small, fuzzy mouse toy that your cat will adore.",
        category: "toy",
        price: 15.99,
        sellerId: 11,
      },
    },
    reviews: {
      4: {
        id: 4,
        rating: 5,
        body: "I can truly attest she is the absolute cutest!!",
        user_id: 11,
        item_id: 1,       
      },
      5: {
        id: 5,
        rating: 5,
        body: "He is old, but still very cute. The other day he meowed at me though!",
        user_id: 11,
        item_id: 2,
      },
      6: {
        id: 6,
        rating: 3,
        body: "My cat loved this toy for a short time! However after about a week, the mouse's tail ripped off. Not very well made.",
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