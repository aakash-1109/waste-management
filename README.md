# Waste Management System

A full-stack web application for managing waste uploads, contests, e-commerce for recycled products, and automated garbage classification using ML models.

## Features
- User authentication and profiles
- Upload and review waste items
- Contest management with voting
- Shop for recycled products
- Admin dashboard and user management
- Machine Learning-based garbage classification (CNN & MobileNet)

## Repository Structure
- `client/` — React frontend
- `server/` — Node/Express backend (APIs, controllers, routes)
- `ml/` — Python ML models and inference (`garbage_classification_cnn.h5`, `garbage_classification_mobilenet.h5`)
- `uploads/` — Uploaded files storage (server/uploads)

## Prerequisites
- Node.js (14+)
- npm or yarn
- Python 3.8+
- pip

## Quick Setup

1. Install server dependencies

```bash
cd server
npm install
```

2. Install client dependencies

```bash
cd ../client
npm install
```

3. (Optional) Setup Python environment and install ML requirements

```bash
cd ../ml
python -m venv venv
venv\\Scripts\\activate   # Windows
pip install -r requirements.txt
```

## Environment Variables
Create a `.env` file in `server/` with the following (example):

- `MONGO_URI` — MongoDB connection string
- `JWT_SECRET` — JSON Web Token secret
- Cloudinary or other storage credentials if used (see `server/config/cloudinary.js`)

## Running the App (Development)

Start the backend server:

```bash
cd server
npm run dev
```

Start the frontend client:

```bash
cd client
npm start
```

Run the ML app (optional):

```bash
cd ml
python app.py
```

## ML Models
Pretrained models live in `ml/`:

- `garbage_classification_cnn.h5`
- `garbage_classification_mobilenet.h5`

The `ml/app.py` provides an example inference endpoint and class mapping in `class_mapping.json`.

## API Endpoints
See the server routes in `server/routes/` for available endpoints (auth, waste, contest, shop, user, admin).

## Contributing
Feel free to open issues or pull requests. Follow standard Git workflow and include tests for new features.

## License
This project is provided as-is. Add a license file if you intend to open-source the repo.

## Contact
For questions, inspect the code or open an issue in this repository.
