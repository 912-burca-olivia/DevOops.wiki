# Week 2
first week as a team of 5.

## Go - why?
- dependency free 
- interest in learning Go (new language for all)

after working with it for 1 weekend...
- granularity for catching errors is solid
- refactored methods worked immediately which is rare! (save for human error)

* need both Go and Gorilla (equi. of Flask)

## Steps for installing go:
1. download latest stable version from: https://go.dev/dl/
2. install it:
- cd Downloads
- sudo tar -C /usr/local -xzf go1.23.6.linux-amd64.tar.gz
- export PATH=$PATH:/usr/local/go/bin
- source ~/.bashrc
3. check installation:
- go version


# Refactoring


## 📂 database.go
| Function        | Responsibility                                      |
|---------------|--------------------------------------------------|
| `connectDB()`   | Establishes a connection to the SQLite database |
| `fetchMessages()` | Fetches timeline messages from the database |

## 📂 handlers.go
| Function           | Responsibility                                      |
|------------------|--------------------------------------------------|
| `timelineHandler()`  | Handles the `/` route, fetches messages, and returns response |
| `writeJSONResponse()` | Formats and sends JSON responses |

## 📂 server.go
| Function           | Responsibility                                      |
|------------------|--------------------------------------------------|
| `initializeRouter()` | Registers all HTTP routes |
| `startServer()`     | Starts the HTTP server on port 8080 |

## 📂 main.go
| Function  | Responsibility                                      |
|---------|--------------------------------------------------|
| `main()`  | Calls `startServer()` to launch the application |

## Docker