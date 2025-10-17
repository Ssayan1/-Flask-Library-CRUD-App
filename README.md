# 📚 Flask Library CRUD App

A simple web application built with **Flask** and **SQLAlchemy** that lets you **add, edit, and delete books** from a personal library database.

---

## 🚀 Features
- View all books
- Add new books
- Edit book ratings
- Delete books
- SQLite database powered by SQLAlchemy ORM

---

## 🧰 Tech Stack
- Python 3
- Flask
- SQLAlchemy
- HTML (Jinja2 templates)

---

## ⚙️ Installation

1️⃣ Clone this repository:
```bash
git clone https://github.com/<your-username>/Flask-Library-App.git
cd Flask-Library-App
```
2️⃣ Install dependencies:
```bash
pip install -r requirements.txt
``` 
3️⃣ Run the application:
```bash
python app.py
```
4️⃣ Open your browser and go to
```
http://127.0.0.1:5000/

```
---
## 📝 Usage
- **View Books**: The homepage displays all books in the library.
- **Add Book**: Click on "Add Book" to open the form for adding a new book.
- **Edit Book**: Click on "Edit" next to a book to update its rating.
- **Delete Book**: Click on "Delete" next to a book to remove it from the library.
- **Database**: The app uses an SQLite database (`books.db`) to store book information.
- **Models**: The `Book` model has fields for `id`, `title`, `author`, and `rating`.
- **Templates**: HTML templates are located in the `templates` folder.
- **Static Files**: CSS and JavaScript files are located in the `static` folder.

---
## 🗂 Folder Structure
```
Flask-Library-App/
│ ├── app.py
│ ├── books.db
│ ├── requirements.txt
│ ├── templates/
│ │   ├── index.html
│ │   ├── add.html
│ │   └── edit.html
│ └── static/
│     ├── styles.css

```
---
## 🤝 Contributing
Contributions are welcome! Please fork the repository and create a pull request with your changes.  
Make sure to follow the existing code style and include tests for new features.
---
## 📄 License
This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details
.
---
## 🙏 Acknowledgements
- [Flask Documentation](https://flask.palletsprojects.com/)
- [SQLAlchemy Documentation](https://docs.sqlalchemy.org/)
- [Jinja2 Documentation](https://jinja.palletsprojects.com/)
- Inspired by various Flask tutorials and projects.
---
Happy coding! 🚀 
