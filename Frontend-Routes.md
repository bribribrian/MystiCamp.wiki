# Frontend Routes
Our components are organized as follows:

- Root
  - App
    - `NavBar`
    - `Main`
    - `Footer`

The following routes, defined in App, will render components between `NavBar` and `Footer`.

-  /
   - Splash
- /login
   - `SessionForm`
- /signup
   - `SessionForm`
- /listings
   - `ListingsIndex`
     - `ListingsIndexItem`
- /listings/:id
   - ListingsShow
     - `Photos`
     - `
     - `Comments`
- /listings/:id
- /bookings
   - `bookings`
- /users/:userId
   - profile (may not need)