## Technologies Used in Converter Service

The **Converter Service** project is built using a variety of tools and technologies to ensure flexibility, scalability, and ease of use. Here are the main components of the tech stack:

### Main Technologies

- **Python (3.10)**: The core programming language used to build the service.
- **Flask (3.0.3)**: The web framework used to create the REST API. This is the central component for managing routes, requests, and responses.
- **Flask-SQLAlchemy (3.1.1)**: Extension for Flask that adds support for SQLAlchemy, a SQL toolkit for Python, enabling easy database integration.
- **SQLAlchemy (2.0.36)**: A powerful ORM (Object Relational Mapper) for database management, used in conjunction with **Flask-SQLAlchemy**.
- **psycopg2-binary (2.9.10)**: PostgreSQL adapter for Python. This allows the application to connect and interact with a PostgreSQL database.
- **Python-dotenv (1.0.1)**: A library to read environment variables from `.env` files, helping with configuration management, especially for sensitive information like API keys and database credentials.

### Additional Libraries

- **ffmpeg-python (0.2.0)**: A wrapper for FFmpeg, used for video processing tasks, such as converting and extracting frames from videos.
- **Pillow (11.0.0)**: A Python Imaging Library (PIL) fork, used for image processing, such as converting and editing image files.
- **PyJWT (2.9.0)**: A library used to handle JSON Web Tokens (JWT) for secure token-based authentication.
- **blinker (1.9.0)**: A fast, simple object-to-object and broadcast signaling library, often used for signals in Flask.
- **cffi (1.17.1)**: A Foreign Function Interface for Python calling C code, used for various low-level operations, such as interacting with C libraries.
- **greenlet (3.1.1)**: A lightweight, cooperative multi-tasking library used internally by **Flask** and **SQLAlchemy** for concurrency support.
- **Werkzeug (3.1.3)**: A comprehensive WSGI utility library used by **Flask** to handle HTTP requests and responses, among other web-related tasks.
- **itsdangerous (2.2.0)**: A library used for securely signing data to ensure it hasn’t been tampered with, useful for generating secure cookies.
- **Jinja2 (3.1.4)**: A templating engine used by **Flask** for rendering HTML templates, if applicable.
- **MarkupSafe (3.0.2)**: A library that ensures strings are safe to be used in HTML/XML contexts, preventing injection attacks.
- **click (8.1.7)**: A package for creating command-line interfaces, useful for managing and running command-line tools in the application.
- **coverage (7.6.4)**: A tool for measuring code coverage during testing, ensuring the application is thoroughly tested.
- **cryptography (43.0.3)**: A library that provides cryptographic recipes and primitives, used for secure data encryption and decryption tasks.
- **future (1.0.0)**: A compatibility layer for running code written for Python 2.x on Python 3.x.
- **zipp (3.20.2)**: A backport of Python 3.9's `zip()` function for older versions of Python.

### Project Dependencies

These dependencies are installed via `pip install -r requirements.txt`, and they provide the necessary functionality for all core operations, including file conversion, database management, and secure communication.

### Docker Configuration

- **Docker**: The project includes a `Dockerfile` and `docker-compose.yml` for creating and managing containers.
- **.dockerignore**: Excludes unnecessary files from being included in Docker images.

### Version Control

- **Git**: The project uses Git for version control, with large file support enabled by **Git LFS**.
