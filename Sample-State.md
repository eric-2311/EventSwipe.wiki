```javascript
{
  entities: {
     users: {
      1: {
        id: 1,
        firstName: "Charlie",
        lastName: "Brown",
        email: "cbrown@example.com",
        bookmarkedEventIds: [1, 2],
        registeredEventIds: [2],
        hostEventIds: [3]
      },
      2: {
       id: 2,
       firstName: "Peppa",
       lastName: "Pig",
       email: "peppig@example.com",
       bookmarkedEventIds: [2]
      },
      3: {
       id: 3,
       firstName: "Meriadoc",
       lastName: "Brandybuck",
       email: "merryb@example.com",
       bookmarkedEventIds: [2, 3],
       registeredEventIds: [3]
      }
     events: {
      1: {
       id: 1,
       hostId: 4,
       title: "EDC Las Vegas 2020",
       description: "EDCLV LETS MAKE SOME NOISE!",
       price: 299.99,
       location: "Las Vegas, Nevada",
       category: Music,
       startDate: 10/02/2020 8:00PM,
       endDate: 10/04/2020 4:00AM
      },
      2: {
       id: 2,
       hostId: 5,
       title: "Oktoberfest NYC",
       description: "Bottom's up!",
       price: 100.00,
       location: "New York City, New York",
       category: Food & Drink,
       startDate: 09/18/2021 5:00PM,
       endDate: 10/04/2021 7:00AM
      },
       3: {
        id: 3,
        hostId: 1,
        title: "Toy Drive",
        description: "Donate your old toys for those in need!", 
        price: 0,
        location: "Hennepin County, Minnesota",
        category: Charity & Causes,
        startDate: 12/01/2020 10:00AM,
        endDate: 12/03/2020 8:00PM
       }
  }
  ui: {
     loading: true/ false
     }
}
       