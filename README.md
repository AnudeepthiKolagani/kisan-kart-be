# Kisan Kart Backend API

This is the backend service for the Kisan Kart application.  
It is built using Node.js and Express.js, with MySQL as the database and Sequelize as the ORM for managing models and migrations.


## Tech Stack

- Node.js
- Express.js
- MySQL
- Sequelize ORM


## Getting Started

Follow the steps below to set up and run the backend locally.

### 1. Clone the Repository and Install Dependencies

```bash
git clone <your-repo-url>
cd <project-folder>
npm install
```

### 2. Set Up MySQL Database

- Install and start MySQL Server.
- Use MySQL Workbench (or any SQL client) for database management and visualization.
- Create a new database:

```sql
CREATE DATABASE kisanKart;
```

Ensure the database is successfully created before proceeding.

### 3. Set UP Cloudinary
Product images are stored using Cloudinary, a cloud-based image and media management service.
- Create an account at https://cloudinary.com/
- After logging in, navigate to your Dashboard.
- Copy the following credentials:
  - Cloud Name
  - API Key
  - API Secret
    
### 4. Environment Configuration

Create a `.env` file in the root directory and add the following configuration and make sure you are not pushing your .env file with any secrets:

```
DB_HOST=localhost
DB_PORT=db_port
DB_USERNAME=root
DB_PASSWORD=your_password
DB_NAME=your_db_name
PORT=port_number

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

Make sure:
- MySQL server is running.
- The credentials match your local MySQL configuration.

### 5. Run Database Migrations

Run the Sequelize migrations to create the required tables:

```bash
npx sequelize-cli db:migrate
```

### 6. Seed Initial Data

Populate the database with initial data:

```bash
npx sequelize-cli db:seed:all
```

### 7. Start the Server

Start the development server:

```bash
npm run dev
```

If using nodemon directly:

```bash
nodemon index.js
```

The server will run at:

```
http://localhost:5000
```

---

## Project Structure

```
config/
controllers/
models/
migrations/
seeders/
routes/
middlewares/
```

## Important Notes

- Ensure MySQL server is running before starting the application.
- Verify that the database credentials in the `.env` file are correct.
- Always run migrations before starting the server if the database is newly created.
