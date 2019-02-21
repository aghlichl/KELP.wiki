```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "jakesmith@yahoo.com",
        password_digest: "cb237cb9c2cd30b0fe56e5260c3c85d5",
        session_token: "74da9DABOqgoipxqQDdygw"
      },
      2: {
        id: 2,
        email: "michelle_chi@gmail.com",
        password_digest: "cb237cb9c2cd30b0fe56e5260c3c85d5",
        session_token: "98na34ABOqg19kjn12inlt2"
      },
      11: {
        id: 11,
        email: "jimmy_butler@gmail.com",
        password_digest: "cb237cb9c2cd30b0fe56e5260c3c85d5",
        session_token: "WdLiluxxZVkPUHsoqnfcQ1YpARuj9Z7or3COA4HNNAv"
        
      },
      25: {
        id: 25,
        email: "password123@aol.com",
        password_digest: "cb237cb9c2cd30b0fe56e5260c3c85d5",
        session_token: "bu4EXqWt5nEeDjTAZcbTKY"
      }
    }
    review: {
      1: {
        id: 1,
        body: "the steak was amazing, had a great time overall",
        rating: 5,
        photos: "",
        num_useful: 0,
        num_cool: 1,
        num_funny: 4, 
        user_id: 25,
        business_id: 1
      },
      2: {
        id: 2,
        body: "bad haircut wont be coming back, barber was friendly",
        rating: 2,
        photos: "",
        num_useful: 0,
        num_cool: 1,
        num_funny: 4, 
        user_id: 1,
        business_id: 3
      },
      3: {
        id: 3,
        body: "nothing special...just a regular chicken",
        rating: 3,
        photos: "",
        num_useful: 0,
        num_cool: 1,
        num_funny: 4, 
        user_id: 2,
        business_id: 2
      }
      11: {
        id: 11,
        body: "the server was rude and the food was mediocre",
        rating: 1,
        photos: "",
        num_useful: 0,
        num_cool: 1,
        num_funny: 4, 
        user_id: 11,
        business_id: 1
        
      },
    }
    business: {
      1: {
        id: 1,
        name: "Ramen Parlor",
        category: "Japanese",
        dollar_sign: 1,
        address: "182 Third St. San Mateo, CA, 94404",
        phone: "(650) 389-1792",
        website: "ramenparlor.com", 
        avg_rating: 3.7,
      },
      2: {
        id: 2,
       name: "Bonchon",
        category: "Japanese",
        dollar_sign: 2,
        address: "572 E El Camino Real Sunnyvale, CA 94087",
        phone: "(408) 720-8689",
        website: "bonchon.com", 
        avg_rating: 4.2,
      },
      3: {
        id: 3,
        name: "Evergreen Barber Shop",
        category: "Barbers",
        dollar_sign: 3,
        address: "964 E Santa Clara St San Jose, CA 95116",
        phone: "(408) 320-2753",
        website: "evergreenbarbershop.com", 
        avg_rating: 3.1,
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review body cannot be blank"],
  },
  session: { currentUserId: 11 }
}
```