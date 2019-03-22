> {
>     entities: {
>         listings: {
>             1: {
>                 id: 1,
>                 title: "A Room with a View @ The Funky Loft w Breakfast",
>                 type: "Entire House",
>                 num_guest: 2,
>                 num_bedroom: 1,
>                 num_bed: 1,
>                 host_id: 1,
>                 long: 40.7128,
>                 lat: 74.0060,
>                 price: 80,
>                 description: "Enjoy your own private room in our funky artist loft! It has a sliding barn door and a mural by a local Brooklyn artist!",
>                 reviewsId: [2, 4],
>                 rentedId: [2, 3]
>             },
>             2: {
>                 id: 2,
>                 title: "Studio Apartment Minutes Away from Time Square",
>                 type: "Entire Apartment",
>                 num_guest: 2,
>                 num_bedroom: 0,
>                 num_bed: 1,
>                 host_id: 3,
>                 long: 40.8128,
>                 lat: 74.2060,
>                 price: 99,
>                 description: "Location, Location, Location - 10 minute bus ride (1 stop) to NYC Times Square.",
>                 reviewsId: [1, 3],
>                 rentedId: [1, 4]
>             },
>         },
>         users: {
>             1: {
>                 id: 1,
>                 email: "hcheon549@gmail.com",
>                 fname: "Eric",
>                 lname: "Cheon",
>                 intro: "Best host you will ever find in New York City!",
>                 listingsId: [1],
>                 authoredReviewId: [1],
>                 rentalsId: [1]
>             },
>             2: {
>                 id: 2,
>                 email: "first@gmail.com",
>                 authoredReviewId: [2],
>                 rentalsId: [2]
>             },
>             3: {
>                 id: 3
>                 email: "third@gmail.com",
>                 listingsId: [2]
>             },
>             4: {
>                 id: 4
>                 email: "fourth@gmail.com",
>                 fname: "Jane",
>                 lname: "Doe",
>                 intro: "World traveler!!",
>                 authoredReviewId: [3, 4],
>                 rentalsId: [3, 4]
>             }
>         }
>     },
>     ui: {
>         loading: true/false
>     },
>     errors: {
>         login: ["Incorrect username/password combination"],
>         signup: ["Invalid username/password"],
>         reservation: ["Dates selected are not available"],
>         listings: ["Must fill in all information"]
>     }
>     session: {
>         currentUserId: 4
>     }
> }