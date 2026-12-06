# Online Bookstore – Frontend

The front end of an online bookstore, with a customer-facing shop, a customer account area and an admin panel for managing the catalogue and users.

## Features

**Shop**
- Home page with book categories, new and top books, special offers, authors, a free-shipping progress bar and publishing info
- Book details page
- Register (two-step), log in and forgot-password flows

**Customer account** (`/account`)
- My account, my orders and my vouchers, with a sidebar for navigation

**Admin panel** (`/admin`)
- Dashboard cards linking to manage books, authors, clients and reviews
- Add modals for books, authors and clients

## Tech stack

- React 18 (Create React App)
- Redux Toolkit + React Redux, with async thunks for API calls
- Axios for HTTP requests to a REST backend
- React Router 6 (nested routes)
- Material UI 5 + Emotion, CSS Modules
- Cloudinary for images

## Project structure

```
src/
  components/  UI pieces grouped by page (home, book, account, admin, manage-*)
  features/    Redux slices, thunks and services (authors)
  pages/       route-level pages
  files/       sample JSON data for books and authors
  store/       Redux store
```

## Getting started

```bash
npm install
npm start
```

The app expects a backend API. Set its base URL in a `.env` file:

```
REACT_APP_BACKEND_API_ENDPOINT=<your-backend-url>
```

Some home page sections use sample data from `src/files/`.

Other scripts: `npm run build`, `npm test`.

## Author

Leonard Peltea · [LinkedIn](https://www.linkedin.com/in/leonardpeltea/) · [GitHub](https://github.com/PelteaLeonard)
