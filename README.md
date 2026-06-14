# Snow Mountain Tracker

Snow Mountain Tracker is a web-based application designed to help users find nearby snow-covered mountains, view weather and road condition information, and manage ski lift reservations through a map-based interface.

This project was created for COMP 583 as a team software engineering project focused on planning, requirements, design, development, testing, deployment, and maintenance.

## Project Purpose

The goal of Snow Mountain Tracker is to improve the ski trip planning experience by giving users a centralized place to:

- Locate nearby mountains with current or forecasted snowfall
- View snow and weather-related mountain data
- Use an interactive map interface
- Create ski lift reservations
- Support future road closure alerts
- Support future trip coordination and shared scheduling features

## My Role

My role on the project focused on the database portion of the system. I helped define reservation-related data requirements and supported the ski lift booking workflow.

I also contributed to the reservation system design, including availability rules, reservation storage, and the backend/database assumptions needed to support ski lift booking features.

## Features

- Interactive map-based mountain search
- Snow and weather data API integration
- IP-based geolocation support
- Ski lift reservation workflow
- Reservation creation and retrieval endpoints
- Backend caching support
- Planned road closure alert functionality
- Planned shared calendar and trip coordination features

## Tech Stack

### Frontend

- Next.js
- React
- JavaScript
- Chakra UI
- Mapbox GL JS

### Backend

- Node.js
- Express.js
- MySQL
- mysql2
- Axios
- Node Cache
- dotenv

### Tools and Deployment Planning

- GitHub
- AWS / EC2 planning
- Nginx reverse proxy planning
- API-based data integration
- SDLC project documentation

## Project Structure

```text
backend/
  api/
    mountains.js
    reservations.js
    roadClosures.js
    weather.js

  controllers/
    bookingsController.js
    locationController.js
    mountainController.js
    weatherController.js

  models/
    database.js

  routes/
    location.js
    mountains.js
    reservations.js
    roadClosures.js
    weather.js

  server.js

frontend/
  components/
    BookingSystem.js
    Calendar.js
    Map.js
    MapComponent.js
    Sidebar.js

  pages/
    _app.js
    index.js

  public/
  styles/
  theme/
```

## Environment Variables

The backend uses environment variables for database and API configuration.

Create a `.env` file inside the `backend/` folder:

```env
MYSQL_HOST=localhost
MYSQL_USER=root
MYSQL_PASSWORD=your_password
MYSQL_DATABASE=snow_mountain_tracker
```

For the frontend, create a `.env.local` file inside the `frontend/` folder:

```env
NEXT_PUBLIC_MAPBOX_TOKEN=your_mapbox_token
```

## Running Locally

### Backend

```bash
cd backend
npm install
npm run dev
```

The backend runs with Node.js and Express.

### Frontend

Open a second terminal window:

```bash
cd frontend
npm install
npm run dev
```

The frontend runs as a Next.js application.

## Notes

This project was built as a team software engineering project. The focus was on applying the Software Development Life Cycle to a real application idea, including requirements gathering, system design, API planning, database-backed reservations, testing, deployment planning, and maintenance planning.
