# Dajango_todo-
Developed a Django-based web app to display products with pagination and user authentication. Implemented features for users to add or remove favorite products, integrated a loading spinner for better UX, and designed a clean, responsive UI using custom CSS.
# 🛍️ Product List Web App (Django)

A Django-based web application that displays a paginated list of products with user authentication and personalized favorites.

## 🚀 Features
- User Registration, Login, and Logout
- Add or Remove Products from Favorites
- Personalized Favorite List per User
- Pagination for Product Listings
- Loading Spinner for Better UX
- Clean and Responsive UI using Custom CSS

## 🧩 Tech Stack
- **Backend:** Django (Python)
- **Frontend:** HTML, CSS, Django Templates
- **Database:** SQLite (Default)
- **Authentication:** Django’s Built-in Auth System

## 📂 Project Structure
todoproject/
├── todo/
│ ├── templates/
│ │ ├── users.html
│ │ ├── favorites.html
│ │ ├── register.html
│ │ ├── login.html
│ ├── static/css/styles.css
│ ├── models.py
│ ├── views.py
│ ├── urls.py
├── todoproject/
│ ├── settings.py
│ ├── urls.py


## ⚙️ Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/product-list-django.git
   cd product-list-django

##Create and activate a virtual environment:
python -m venv venv
venv\Scripts\activate   # On Windows

##Install dependencies:
pip install -r requirements.txt

##Run migrations:
python manage.py migrate

##Start the development server:
python manage.py runserver

Open your browser at:
👉 http://127.0.0.1:8000/


