```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "johnsmith@gmail.com",
        fname: "John",
        lname: "Smith",
        booking: [1, 5]
      },
      2: {
        id: 2,
        email: "lilyhigden@gmail.com",
        fname: "Lily",
        lname: "Higden",
        booking: [12]
      },
      3: {
        id: 3,
        email: "kellyjohnson12@gmail.com",
        fname: "Kelly",
        lname: "Johnson",
        booking: [7, 32]
    },
      4: {
        id: 4,
        email: "someone@gmail.com",
        fname: "Some",
        lname: "One",
        booking: [17, 33]
      },
      5: {
        id: 5,
        email: "jsoisan80@gmail.com",
        fname: "Jaden",
        lname: "Soisan",
        booking: [9, 22]
      },
    },

    spots: {
      1: {
        id: 1,
        title: "Home, sweet home",
        host_id : 10,
        price: 130,
        lat: 123.45,
        long: 234.56,
        description: "Perfect location, near train station, quiet, breakfast provided",
        address: "123 broadway, New York, NY, 100011",
        num_bedrooms: 1,
        num_beds: 2,
        num_guest: 4,
        amenities: [1, 2, 7,9],
      },
      2: {
        id: 2,
        title: "The Joshua Tree House",
        host_id : 125,
        price: 258,
        lat: 55489,
        long: 5659,
        description: "The Joshua Tree House is a two bed two bath 1949 hacienda located 10 minutes from the west entrance of Joshua Tree National Park in Joshua Tree, CA. ",
        address: "1502, 5th St, Twentynine Palms, CA 92278",
        num_bedrooms: 2,
        num_beds: 4,
        num_guest: 8,
        amenities: [1, 2, 8],
      },
      3: {
        id: 3,
        title: "MY LITTLE PARIS IN LOS ANGELES With free parking.",
        host_id : 15,
        price: 120,
        lat: 35.659,
        long: 5698.56,
        description: "You will be ask to leave if any of the activities listed above happen.I LIVE NEXT DOOR AND SECURITY WILL LET ME KNOW RIGHT AWAY. ",
        address: "418 S Spring St, Los Angeles, CA 90013",
        num_bedrooms: 3,
        num_beds: 7,
        num_guest: 14,
        amenities: [5, 7, 8, 9],
      },
    },

    amenities: {
      1: {
        id: 1,
        name: "dryer",
        spots: [1, 3]
      },
      5: {
        id: 5,
        name: "kitchen",
        spots: [3, 5, 16]
      }
    },

    bookings: {
      1: {
        id: 1,
        spot_id: 2,
        owner_id: 125,
        guest_id: 2,
        num_guest: 4,
        start_date: 7 / 20 / 2019,
        end_date: 7 / 23 / 2019,
      },
      2: {
        id: 2,
        spot_id: 1,
        owner_id: 1,
        guest_id: 2,
        num_guest: 3,
        start_date: 6 / 20 / 2019,
        end_date: 6 / 23 / 2019,
      },
      3: {
        id: 3,
        spot_id: 3,
        owner_id: 15,
        guest_id: 25,
        num_guest: 10,
        start_date: 9 / 20 / 2019,
        end_date: 9 / 23 / 2019,
      },
    },

    reviews: {
      1: {
        id: 1,
        spot_id: 1,
        user_id: 2,
        body: "awesome place to stay!",
        ratings: 5,
      },
    },

    ui: {
      showModal: ture/false,
      loading: true/false,
    },

    errors: {
      login: ["Cannot Find User", "Incorrect password. Try again."],
    },

    session: { currentUserId: 3 },
  }
}
```