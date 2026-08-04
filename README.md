# 🚗 Python Master - Django Cars

A complete car marketplace built with **Django**, where users can browse vehicles, search for cars, and authenticated users can manage vehicle listings. Images are stored using **Amazon AWS**, providing scalable cloud storage.

## 📷 Preview

### Home Page
![Home](./screenshots/home.png)

### Edit Car
![Create Car](./screenshots/edit_car.png)

### Car Details
![Details](./screenshots/detail_car.png)

### Register User
![Edit](./screenshots/resgister_user.png)

---

## ✨ Features

- 🔐 User Authentication
  - Register
  - Login
  - Logout

- 👤 User Roles
  - Anonymous users can browse available cars.
  - Authenticated users can register new vehicles.
  - Admin users have full management access through the Django Admin Panel.

- 🚗 Car Management
  - Create new cars
  - Edit car information
  - Delete cars
  - View detailed information
  - Upload car photos

- 🔎 Search System
  - Search cars by model name.

- ☁️ Cloud Storage
  - Car images are stored on Amazon AWS.

---

## 🛠 Technologies Used

- Python
- Django
- HTML5
- CSS3
- SQLite
- AWS S3
- Pillow
- Bootstrap (if used)

---

## 📁 Project Structure

```
cars/
│
├── app/
├── accounts/
├── templates/
├── static/
├── media/
├── requirements.txt
└── manage.py
```

---

## ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Python_Master_Django_Cars.git
```

Enter the project folder

```bash
cd Python_Master_Django_Cars
```

Create a virtual environment

```bash
python -m venv venv
```

Activate the environment

Windows

```bash
venv\Scripts\activate
```

Linux/macOS

```bash
source venv/bin/activate
```

Install the dependencies

```bash
pip install -r requirements.txt
```

Run migrations

```bash
python manage.py migrate
```

Start the server

```bash
python manage.py runserver
```

---

## 📌 Future Improvements

- Favorite cars
- Contact seller
- Pagination
- Responsive improvements
- Price formatting
- REST API
- Docker deployment

---

## 📖 What I Learned

During this project I practiced:

- Django Models
- Forms
- Authentication
- CRUD Operations
- User Permissions
- File Uploads
- AWS S3 Integration
- Template Inheritance
- Static and Media Files
- Search with Django ORM

---

## 👨‍💻 Author

Arthur Auday

- GitHub: https://github.com/Arthur-A-Abreu
- LinkedIn: https://www.linkedin.com/in/arthur-auday-abreu/
