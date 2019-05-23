{
  entities: {
      users: {
        1: {
          id: 1,
          email: "johnsmith@gmail.com",
          fname: "John",
          lname: "Smith",
        },
        2: {
          id: 2,
          email: "lilyhigden@gmail.com",
          fname: "Lily",
          lname: "Higden",
        },
        3: {
          id: 3,
          email: "kellyjohnson12@gmail.com",
          fname: "Kelly",
          lname: "Johnson",
       },
        4: {
          id: 4,
          email: "someone@gmail.com",
          fname: "Some",
          lname: "One",
        },
        5: {
          id: 5,
          email: "jsoisan80@gmail.com",
          fname: "Jaden",
          lname: "Soisan",
        },
      },


    spots: {
      1: {
        id: 1,
        title: "Home, sweet home",
        host_id : 10,
        price: 130,
        lat: 123.45
        long: 234.56
        description: "Perfect location, near train station, quiet, breakfast provided",
        address: "123 broadway, New York, NY, 100011",
        num_bedrooms: 1,
        num_beds: 2,
        num_guest: 4,
      },
      2: {
        id: 2,
        title: "The Joshua Tree House",
        host_id : 125,
        price: 258,
        lat: 55489,
        long: 5659,
        description: "The Joshua Tree House is a two bed two bath 1949 hacienda located 10 minutes from the west 
        entrance of Joshua Tree National Park in Joshua Tree, CA. ",
        address: "1502, 5th St, Twentynine Palms, CA 92278",
        num_bedrooms: 2,
        num_beds: 4,
        num_guest: 8,
      },
      3: {
        id: 3,
        title: "MY LITTLE PARIS IN LOS ANGELES With free parking.",
        host_id : 15,
        price: 120,
        lat: 35.659,
        long: 5698.56,
        description: "You will be ask to leave if any of the activities listed above happen.
         I LIVE NEXT DOOR AND SECURITY WILL LET ME KNOW RIGHT AWAY. ",
        address: "418 S Spring St, Los Angeles, CA 90013",
        num_bedrooms: 3,
        num_beds: 7,
        num_guest: 14,
      },
    },

      
    bookings: {
      1: {
        id: 1,
        spot_id: 2,
        owner_id: 125,
        guest_id: 2,
        num_guest: 4
        start_date: 7 / 20 / 2019,
        end_date: 7 / 23 / 2019,
      },
      2: {
        id: 2,
        spot_id: 1,
        owner_id: 1,
        guest_id: 2,
        num_guest: 3
        start_date: 6 / 20 / 2019,
        end_date: 6 / 23 / 2019,
      },
      3: {
        id: 3,
        spot_id: 3,
        owner_id: 15,
        guest_id: 25,
        num_guest: 10
        start_date: 9 / 20 / 2019,
        end_date: 9 / 23 / 2019,
      },
    },


    reviews: {
      1: {
        id: 1,
        spot_id: 1,
        user_id: 2,
        body: "awesome place to stay!"
        ratings: 5,
      }
    },


    errors: {
      login: ["Cannot Find User", "Incorrect password. Try again."],
    },

    session: { currentUserId: 2 },
  }
}

