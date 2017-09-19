# Sample State
    {
      entities: {
        spots: {
            reviews: [1,54,2], 
            1: {
            id: 1,
            title: "Disney Castle",
            body: "Great location- right next to the small world ride.",
            author_id: 12,
            img_url: "https://upload.wikimedia.org/wikipedia/commons/thumb/5/52/Cinderella_Castle_2013_Wade.jpg/1200px-
    Cinderella_Castle_2013_Wade.jpg"
            
        
          },
          2: {
            id: 2,
            title: "Surf Camper Van",
            body: "Wake up, surf. Catch wave, surf. Sit down, surf. Stand up, surf. Siesta, surf. Wake up, surf. Pitted, 
    surf. Pitted, surf.",
            author_id: 5,
            reviews: "It's bigger on the inside!"
            img_url: "http://www.hawaiisurfcampers.com/wp-content/uploads/2016/04/Camper-van-Hawaii-Oahu.jpg"
          },
          3: {
            id: 3,
            title: "Wine Country Yurt",
            body: "Come enjoy the rustic outdoors with the glamour of royalty!",
            author_id: 12,
            reviews: "The owners were very hands-off. We enjoyed the solitude."
            img_url: "http://cdn0.wideopencountry.com/wp-content/uploads/2017/06/yurt-793x526.png"
          }
        },
        users: {
          8: {
            id: 8,
            fname: "Delilah",
            lname: "Haythereian"
            img_url: "https://sc01.alicdn.com/kf/UT8Ur47XURaXXagOFbXo/t-shirts-plain-white-round-neck-t.jpg"
          }
        }
      },
      ui: {
        loading: true/false
      },
      errors: {
        login: ["Incorrect username/password combination"],
        spotForm: ["You must fill out all fields"],
        reviewForm: ["You must fill out all fields"],
      },
      session: {
        currentUser: {
          id: 34,
          fname: "Hans"
          lname: "Florine"
          img_url: "http://www.hansflorine.com/wp-content/uploads/2014/07/rebrostrum01.jpg"
          bookings: 12
        }
      }
    }