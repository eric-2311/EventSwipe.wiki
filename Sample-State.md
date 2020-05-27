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
       bookmarkedEventIds: [2, 3]
       registeredEventIds: [3]
      }
     events: {
      1: {
       id: 1,
       hostId: 4,
       title: "EDC Las Vegas 2021",
       description: "EDCLV LETS MAKE SOME NOISE!",
       price: 299.99,
       location: Las Vegas, Nevada,
       category: music
       
       
       