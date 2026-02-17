# Webserv

A high-performance HTTP/1.1 web server written in C++98, implementing core web server functionalities including static file serving, CGI execution, and multiple virtual hosts support.

## 📋 Table of Contents

- [About](#about)
- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Project Structure](#project-structure)
- [Testing](#testing)
- [Authors](#authors)

## 🎯 About

**Webserv** is a custom HTTP server implementation that follows the HTTP/1.1 protocol standards. Built entirely in C++98, this project demonstrates advanced networking concepts, non-blocking I/O operations using `poll()`, and efficient request/response handling.

This server is capable of:
- Serving static websites
- Handling multiple simultaneous client connections
- Executing CGI scripts (Python, etc.)
- Managing virtual hosts
- Processing file uploads (multipart/form-data)
- Auto-indexing directories
- Custom error pages

## ✨ Features

### Core Functionality
- **HTTP/1.1 Protocol**: Full implementation of GET, POST, and DELETE methods
- **Non-blocking I/O**: Efficient event-driven architecture using `poll()`
- **Multiple Virtual Hosts**: Support for multiple server configurations on different ports
- **CGI Support**: Execute dynamic scripts (Python, PHP, etc.)
- **File Upload**: Handle multipart/form-data and application/x-www-form-urlencoded
- **Auto-index**: Automatic directory listing when enabled
- **Custom Error Pages**: Configurable error pages for different HTTP status codes
- **Request Timeout**: Automatic client disconnection after timeout
- **Chunked Transfer Encoding**: Support for chunked request bodies

### Supported Content Types
- HTML, CSS, JavaScript
- Images (JPEG, PNG, GIF, etc.)
- JSON, XML
- Plain text
- Binary files

### HTTP Methods
- **GET**: Retrieve resources and execute CGI scripts
- **POST**: Upload files and submit form data
- **DELETE**: Remove files from the server

## 🔧 Requirements

- **C++ Compiler**: g++ or clang++ with C++98 standard support
- **Operating System**: Linux or macOS
- **Python 3**: (Optional) For CGI scripts
- **Make**: Build automation tool

## 📦 Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Webserv
   ```

2. **Compile the server**
   ```bash
   make
   ```

3. **The executable `webserv` will be created in the project root**

## 🚀 Usage

### Basic Usage

Run the server with a configuration file:

```bash
./webserv ServConfigue/default.conf
```

### Configuration File

The server requires a configuration file that defines:
- Server ports and hostnames
- Root directories
- Location-specific rules
- CGI settings
- Error pages

Example minimal configuration:

```nginx
server {
    server_name localhost;
    listen 8080;
    host localhost;
    root ./websites;
    index index.html;
    client_max_body_size 3M;
    error_page Error.html;

    location / {
        allow_methods GET POST DELETE;
        autoindex on;
    }
}
```

### Access the Server

Once running, access the server in your browser:
- Default: `http://localhost:8080`
- With virtual host: `http://bibou:8080` (add to `/etc/hosts` if needed)

### Stop the Server

Press `Ctrl+C` to gracefully shutdown the server.

## ⚙️ Configuration

### Server Block Directives

| Directive | Description | Example |
|-----------|-------------|---------|
| `server_name` | Virtual host name | `server_name localhost;` |
| `listen` | Port number | `listen 8080;` |
| `host` | Bind address | `host localhost;` |
| `root` | Root directory for files | `root ./websites;` |
| `index` | Default index file | `index index.html;` |
| `client_max_body_size` | Max request body size | `client_max_body_size 3M;` |
| `error_page` | Custom error page | `error_page Error.html;` |

### Location Block Directives

| Directive | Description | Example |
|-----------|-------------|---------|
| `allow_methods` | Allowed HTTP methods | `allow_methods GET POST;` |
| `autoindex` | Enable directory listing | `autoindex on;` |
| `try_file` | Fallback file | `try_file file.html;` |
| `cgi_path` | CGI interpreter path | `cgi_path /usr/bin/python3;` |
| `cgi_ext` | CGI file extension | `cgi_ext .py;` |
| `cgi_timeout` | CGI execution timeout | `cgi_timeout 5;` |
| `upload_to` | Upload directory | `upload_to /uploads;` |
| `return` | Redirect URL | `return /index.html;` |

### Multiple Servers

You can configure multiple virtual hosts in the same configuration file:

```nginx
server {
    server_name localhost;
    listen 8080;
    # ... configuration ...
}

server {
    server_name example.com;
    listen 8080;
    # ... configuration ...
}
```

## 📁 Project Structure

```
Webserv/
├── Includes/           # Header files
│   ├── Server.hpp
│   ├── Client.hpp
│   ├── Request.hpp
│   ├── Response.hpp
│   └── ...
├── Srcs/              # Source files
│   ├── main.cpp
│   ├── Server/        # Server core
│   ├── Clients/       # Client handling
│   ├── request/       # Request parsing
│   ├── response/      # Response generation
│   ├── ConfigParser/  # Config file parsing
│   └── Cgi/          # CGI execution
├── ServConfigue/      # Configuration files
│   └── default.conf
├── websites/          # Static website files
│   ├── index.html
│   ├── Error.html
│   └── cgi-bin/      # CGI scripts
├── Makefile
└── README.md
```

## 🧪 Testing

### Test with curl

```bash
# GET request
curl http://localhost:8080/

# POST file upload
curl -X POST -F "file=@image.jpg" http://localhost:8080/cgi-bin/uploader.py

# DELETE request
curl -X DELETE http://localhost:8080/file.txt
```

### Test with Python script

The project includes test scripts:

```bash
# Test multiple simultaneous clients
python3 test_async_clients.py
```

### Load Testing

Use tools like `siege` for load testing:

```bash
siege -c 100 -t 30s http://localhost:8080/
```

## 🛠️ Development

### Building

```bash
make          # Compile the project
make clean    # Remove object files
make fclean   # Remove object files and executable
make re       # Rebuild from scratch
```

### Compilation Flags

- `-Wall -Wextra -Werror`: Strict warnings
- `-std=c++98`: C++98 standard compliance
- `-I$(INC_DIR)`: Include directory

## 📝 Notes

- The server is fully compliant with C++98 standard
- Uses `poll()` for efficient I/O multiplexing
- Implements non-blocking sockets for all connections
- Supports persistent connections (HTTP keep-alive)
- Handles concurrent clients efficiently
- Includes timeout mechanism for idle connections

## 🐛 Known Limitations

- HTTP/1.1 only (no HTTP/2 support)
- No SSL/TLS support (HTTP only, not HTTPS)
- C++98 standard (no modern C++ features)

## 👥 Authors

- **ttreichl** - [@42lausanne](https://github.com/42lausanne)
- **proton** - [@42lausanne](https://github.com/42lausanne)

## 📄 License

This project is part of the 42 School curriculum.

---

**Note**: This is an educational project developed as part of the 42 School curriculum. It demonstrates core concepts of network programming, HTTP protocol implementation, and server architecture.

