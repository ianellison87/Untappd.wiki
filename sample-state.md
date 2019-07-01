```js
{
 entities: {
  reviews: {
    1: {
      id: 1,
      body: "ale was flat and weak",
      rating: 2.25,
      authorId: 3,
      beerId: 6,
    },
    2: {
      id: 2,
      body: "skooma was to die for",
      rating: 4.50,
      authorId: 4,
      beerId: 12,
    }
    3: {
      id: 3,
      body: "argonians all over the place, not cool",
      rating: .25,
      authorId: 7,
      beerId: 10,
    },
    beers: {
      20: {
        id: 20,
        name: "witch mothers brew",
        breweryId: 6,
        IBU: 12,
        ABV: 9.3%
      }
      21: {
        name: "standard ale",
        breweryId: 6,
        IBU: 40,
        ABV: 5.2%
      }
    }
    breweries: {
      7: {
      id: 7,
      name: Riften Inn,
      location: Riften,
      }
      12: {
        id: 12,
        name: "Ald'ruhn",
        location: "Under the Scar"
      }
    }
    users : {
      3: {
        id: 3,
        username: Edawg87,
        email: ianellison87@yahoo.com,
      }
      4: {
        id: 4,
        username: dirtyGoni,
        email: marshIsHome@themarh.com,
      }
    }
  }
   errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Fill in your review bud"],
 },
  session: { currentUserId: 4 },
  UI: { }
}