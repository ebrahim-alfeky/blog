# 📝 Django Blog Application

## 📌 Overview

A full-featured blog web application built with **Django 4.2** and  **Bootstrap 5** , providing a complete blogging experience including  **user authentication, profile management, post creation and management, comments, likes, tagging, image uploads, pagination, filtering, and AJAX-powered interactions** .

The application follows Django's **MVT (Model-View-Template)** architecture and provides a modern, responsive interface for users to create, manage, and interact with blog content.

---

## ✨ Key Features

### 🔐 User Authentication

* Signup with profile image upload
* Login and logout functionality
* User profile management
* Update username and profile picture
* Account deletion with confirmation
* Django's built-in authentication system
* Login protection for authenticated features

### 📝 Post Management

* Create posts with:
  * Title
  * Content
  * Image
  * Tags
* Update posts with image support
* Delete posts with confirmation
* Post listing with pagination
* 5 posts per page
* Filter posts by tags
* Post ownership validation
* Display post creation timestamps

### 💬 Comments System

* Add comments to posts
* Optional image attachments
* Delete comments by their owners
* View comments with username and timestamps
* AJAX-based comment loading
* Comments displayed inside Bootstrap modals
* AJAX-based comment creation
* AJAX-based comment deletion
* Dynamic comment updates without page reload

### ❤️ Likes System

* Toggle likes using AJAX
* Real-time like count updates
* Visual feedback using heart icons
* One like per user per post
* Per-user like tracking
* Like/unlike without page reload

### 🏷️ Tagging System

* Pre-defined tags
* Emoji-supported tags
* Filter posts by tags
* Display tags on posts
* Tag-based blog navigation

### 👤 User Profiles

* Dedicated profile page
* Profile image upload
* Username update
* Display user's posts
* Account deletion
* User avatar displayed throughout the application

### 🎨 UI/UX Features

* Responsive design using Bootstrap 5
* Bootstrap Icons
* Modal dialogs for comments
* Modal dialogs for creating and updating posts
* Responsive navigation bar
* Pagination
* Tag filtering
* Scroll-to-top button
* Smooth hover animations
* Mobile-friendly layout
* AJAX-powered interactions

---

## 🛠️ Technology Stack

| **Category**           | **Technology**      |
| ---------------------------- | ------------------------- |
| **Backend Framework**  | Django 4.2.20             |
| **Frontend Framework** | Django Templates          |
| **UI Framework**       | Bootstrap 5               |
| **Icons**              | Bootstrap Icons           |
| **Database**           | SQLite                    |
| **AJAX**               | Fetch API                 |
| **Image Processing**   | Pillow 11.1.0             |
| **HTML Parsing**       | BeautifulSoup4            |
| **Architecture**       | MVT (Model-View-Template) |

---

## 📁 Project Structure

```text
ebrahim-alfeky-blog/
├── manage.py
├── requirements.txt
├── README.md
│
├── blogapp/                     # Main Blog Application
│   ├── __init__.py
│   ├── admin.py                # Admin panel registration
│   ├── apps.py                 # App configuration
│   ├── models.py               # Database models
│   ├── views.py                # Application views
│   ├── urls.py                 # URL routing
│   ├── tests.py                # Test cases
│   │
│   ├── migrations/
│   │   ├── 0001_initial.py
│   │   ├── 0002_comment_image_post_likes.py
│   │   ├── 0003_remove_post_likes_likes.py
│   │   ├── 0004_alter_likes_likes.py
│   │   ├── 0005_rename_likes_likes_like.py
│   │   └── __init__.py
│   │
│   └── templates/
│       ├── main.html            # Base template
│       ├── BlogPage.html        # Blog listing page
│       ├── LoginPage.html       # Login page
│       ├── SignupPage.html      # Signup page
│       └── ProfilePage.html     # User profile page
│
└── project/                     # Project Configuration
    ├── __init__.py
    ├── settings.py              # Django settings
    ├── urls.py                  # Root URL configuration
    ├── asgi.py                  # ASGI configuration
    └── wsgi.py                  # WSGI configuration
```

---

## 🚀 Installation & Setup

### 1. Clone & Navigate

```bash
git clone <repository-url>
cd ebrahim-alfeky-blog
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

Activate the virtual environment:

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 5. Create Superuser

```bash
python manage.py createsuperuser
```

### 6. Run Development Server

```bash
python manage.py runserver
```

### 7. Access the Application

```text
Blog Home:
http://localhost:8000/

Admin Panel:
http://localhost:8000/admin/
```

---

# 📡 URL Endpoints

## 🔐 Authentication & Profile

| **Method** | **Endpoint** | **Description** | **Auth Required** |
| ---------------- | ------------------ | --------------------- | ----------------------- |
| GET/POST         | `/login/`        | User login            | ❌ No                   |
| GET/POST         | `/signup/`       | User registration     | ❌ No                   |
| GET              | `/userInfo/`     | View user profile     | ✅ Yes                  |
| POST             | `/userInfo/`     | Update profile        | ✅ Yes                  |
| DELETE           | `/userInfo/`     | Delete account        | ✅ Yes                  |
| GET              | `/logout/`       | Logout user           | ✅ Yes                  |

---

## 📝 Posts

| **Method** | **Endpoint**    | **Description** | **Auth Required** |
| ---------------- | --------------------- | --------------------- | ----------------------- |
| GET              | `/Blog/`            | Display blog posts    | ❌ No                   |
| POST             | `/createPost/`      | Create a new post     | ✅ Yes                  |
| POST             | `/updatePost/{id}/` | Update a post         | ✅ Yes                  |
| GET              | `/deletePost/{id}/` | Delete a post         | ✅ Yes                  |

---

## 💬 Comments

| **Method** | **Endpoint**       | **Description**   | **Auth Required** |
| ---------------- | ------------------------ | ----------------------- | ----------------------- |
| GET              | `/getComment/`         | Get comments using AJAX | ❌ No                   |
| POST             | `/createComment/{id}/` | Add a comment           | ✅ Yes                  |
| POST             | `/deleteComment/{id}/` | Delete a comment        | ✅ Yes                  |

---

## ❤️ Likes

| **Method** | **Endpoint** | **Description**       | **Auth Required** |
| ---------------- | ------------------ | --------------------------- | ----------------------- |
| POST             | `/likes/`        | Toggle post like using AJAX | ✅ Yes                  |

---

# 📝 API Usage Examples

## 1. Signup

```http
POST /signup/
Content-Type: multipart/form-data
```

```text
username=john_doe
password=SecurePass123!
profile_image=avatar.jpg
```

**Response:**

Redirects the user to the login page after successful registration.

---

## 2. Login

```http
POST /login/
Content-Type: application/x-www-form-urlencoded
```

```text
username=john_doe
password=SecurePass123!
```

**Response:**

Redirects the authenticated user to the blog page.

---

## 3. Create Post

```http
POST /createPost/
Content-Type: multipart/form-data
```

```text
tag=1
title=My First Blog Post
content=This is the content of my first blog post...
image=post_image.jpg
```

**Response:**

Redirects the user to the blog page.

---

## 4. Update Post

```http
POST /updatePost/1/
Content-Type: multipart/form-data
```

```text
tag=1
title=Updated Title
content=Updated content...
image=new_image.jpg
```

**Response:**

Redirects the user to the previous page.

---

## 5. Delete Post

```http
GET /deletePost/1/
```

**Response:**

Redirects the user back to the previous page after deleting the post.

---

## 6. Get Comments

```http
GET /getComment/?post_id=1
```

**Response:**

```json
{
    "comments": [
        {
            "id": 1,
            "user__id": 1,
            "user__username": "john_doe",
            "image": "blog_images/comment_img.jpg",
            "content": "Great post!",
            "created_at": "2025-03-19T10:00:00Z"
        }
    ],
    "current_user": 1
}
```

---

## 7. Create Comment

```http
POST /createComment/1/
Content-Type: multipart/form-data
```

```text
content=This is a comment
image=comment_image.jpg
```

**Response:**

```json
{}
```

---

## 8. Delete Comment

```http
POST /deleteComment/1/
```

**Response:**

```json
{}
```

---

## 9. Toggle Like

```http
POST /likes/
Content-Type: application/x-www-form-urlencoded
X-CSRFToken: <csrf_token>
```

```text
post_id=1
```

**Response:**

```json
{
    "message": "success",
    "likes_count": 5,
    "is_liked": true
}
```

---

## 10. Update Profile

```http
POST /userInfo/
Content-Type: multipart/form-data
```

```text
username=john_doe_updated
profile_image=new_avatar.jpg
```

**Response:**

Redirects the user to the profile page.

---

## 11. Delete Account

```http
DELETE /userInfo/
X-CSRFToken: <csrf_token>
```

**Response:**

Redirects the user to the signup page after successful account deletion.

---

# 🗄️ Database Schema

## User

Uses Django's built-in `User` model.

Standard fields include:

* `username`
* `email`
* `password`
* `first_name`
* `last_name`
* `is_active`

---

## UserProfile

| **Field**   | **Type** | **Description**  |
| ----------------- | -------------- | ---------------------- |
| `user`          | OneToOneField  | Link to User model     |
| `profile_image` | ImageField     | User's profile picture |

---

## Tag

| **Field** | **Type** | **Description** |
| --------------- | -------------- | --------------------- |
| `name`        | CharField(100) | Tag name with emojis  |

---

## Post

| **Field** | **Type**   | **Description** |
| --------------- | ---------------- | --------------------- |
| `user`        | ForeignKey(User) | Post author           |
| `tag`         | ForeignKey(Tag)  | Post tag/category     |
| `title`       | CharField(200)   | Post title            |
| `content`     | TextField        | Post content          |
| `image`       | ImageField       | Optional post image   |
| `created_at`  | DateTimeField    | Creation timestamp    |

---

## Likes

| **Field** | **Type**   | **Description** |
| --------------- | ---------------- | --------------------- |
| `user`        | ForeignKey(User) | User who liked        |
| `post`        | ForeignKey(Post) | Liked post            |
| `like`        | BooleanField     | Like status           |

---

## Comment

| **Field** | **Type**   | **Description**  |
| --------------- | ---------------- | ---------------------- |
| `post`        | ForeignKey(Post) | Related post           |
| `user`        | ForeignKey(User) | Comment author         |
| `content`     | TextField        | Comment content        |
| `image`       | ImageField       | Optional comment image |
| `created_at`  | DateTimeField    | Creation timestamp     |

---

# 🔄 Data Relationships

```text
User (1) ----< Post (M)
User (1) ----< Comment (M)
User (1) ----< Likes (M)
User (1) ----o UserProfile (1)

Post (1) ----< Comment (M)
Post (1) ----< Likes (M)
Post (M) ----o Tag (1)

Tag (1) ----< Post (M)
```

---

# 🎨 UI Components

## Navigation Bar

* Site logo / brand
* Profile link
* User avatar
* Username
* Login / Logout buttons
* Responsive mobile menu

## Blog Page

Each post displays:

* Author avatar
* Author username
* Tag badge
* Post image
* Title
* Content
* Comment count
* Like button
* Like count
* Timestamp
* Update/Delete buttons for post owner

Additional features:

* Tag filter bar
* Create post button
* Pagination
* Comments modal

## Comments Modal

The comments modal provides:

* List of comments
* Username
* Comment content
* Optional comment image
* Timestamp
* Delete comment button for comment owners
* Comment creation form
* AJAX-based comment loading

## Profile Page

The profile page provides:

* Large user avatar
* Username
* User's posts
* Profile update form
* Profile image upload
* Account deletion button
* Delete account confirmation

## Authentication Pages

### Login Page

* Username input
* Password input
* Validation
* Authentication feedback

### Signup Page

* Username input
* Password input
* Profile image upload
* Registration validation

---

# 📱 Responsive Design

The application is fully responsive using  **Bootstrap 5** .

### Desktop

* Full-width layout
* Centered content cards
* Responsive navigation
* Optimized post layout

### Tablet

* Responsive grid
* Adaptive spacing
* Flexible post cards

### Mobile

* Stacked content
* Responsive navigation menu
* Mobile-friendly forms
* Responsive modals
* Touch-friendly buttons

---

# ⚡ AJAX Functionality

The application uses the browser's **Fetch API** for asynchronous interactions.

AJAX is used for:

* Loading comments
* Creating comments
* Deleting comments
* Toggling likes
* Updating like counts
* Updating like button states

This provides a smoother user experience without unnecessary full-page reloads.

---

# 🔧 Configuration

## Media Files

```python
MEDIA_URL = '/media/'
MEDIA_ROOT = os.path.join(BASE_DIR, 'media')
```

## Static Files

```python
STATIC_URL = 'static/'
```

## Database

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / 'db.sqlite3',
    }
}
```

## Installed Apps

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'blogapp',
    'bootstrap5',
]
```

---

# 🧪 Testing

## Run Tests

```bash
python manage.py test blogapp
```

## Test Data Generation

The project can be extended with test data for:

* Creating test users
* Creating tags
* Creating posts
* Creating comments
* Creating likes

Additional test cases can also be added to `blogapp/tests.py` for:

* Authentication flows
* Profile management
* Post CRUD operations
* Comment operations
* Like functionality
* Tag filtering
* Pagination
* Ownership permissions
* Image uploads

---

# 🐛 Troubleshooting

## 1. "This username is already exist"

Choose a different username or check existing users through the Django admin panel.

## 2. "Username or Password is invalid"

Verify the entered credentials and make sure the username and password are correct.

## 3. Images Not Displaying

Ensure the following configuration exists:

```python
MEDIA_URL = '/media/'
MEDIA_ROOT = os.path.join(BASE_DIR, 'media')
```

Also make sure media URLs are configured correctly in the project URL configuration during development.

## 4. CSRF Token Missing

Ensure Django forms contain:

```django
{% csrf_token %}
```

For AJAX requests, include the CSRF token in the `X-CSRFToken` request header.

## 5. AJAX Requests Failing

Check:

* Browser developer console
* Network requests
* URL patterns
* CSRF token
* Fetch API requests
* JavaScript errors

---

# 🔒 Security Best Practices

1. **CSRF Protection** - All forms use Django's CSRF protection.
2. **Authentication Protection** - Sensitive views require authenticated users.
3. **Object Ownership** - Users can only modify or delete their own content.
4. **Password Hashing** - Django's built-in password hashing is used.
5. **XSS Prevention** - Django automatically escapes template variables.
6. **File Upload Handling** - Uploaded images are handled through Django's `ImageField`.
7. **Session Authentication** - Django sessions are used for user authentication.
8. **User-specific Likes** - Like state is tracked per user and post.
9. **Protected Account Management** - Profile and account operations require authentication.

---

# 📦 Dependencies

```text
asgiref==3.8.1
beautifulsoup4==4.13.3
Django==4.2.20
django-bootstrap-v5==1.0.11
pillow==11.1.0
soupsieve==2.6
sqlparse==0.5.3
typing_extensions==4.12.2
tzdata==2025.1
```

---

# 🤝 Contributing

1. Fork the repository
2. Create a feature branch:

```bash
git checkout -b feature/amazing-feature
```

3. Commit your changes:

```bash
git commit -m "Add amazing feature"
```

4. Push to the branch:

```bash
git push origin feature/amazing-feature
```

5. Open a Pull Request.

---

# 📄 License

This project is proprietary and confidential.

---

# 👨‍💻 Author

**Ebrahim Alfeky**

---

# 🙏 Acknowledgments

* Django community
* Bootstrap 5
* Bootstrap Icons
* Pillow
* BeautifulSoup4
