# Topics

## 1. Basic Level: To-Do List Manager

This exercise focuses on **fundamental data structures, input/output operations, and control flow logic**.

### Application: To-Do List (Command Line/Console Application)

| Feature | Learning Objective |
| :--- | :--- |
| **Add Task** | Process string input, store in a basic data structure ($\text{Array/List/Slice}$). |
| **Display List** | Iteration (looping), output formatting. |
| **Mark as Complete** | Access and update the status ($\text{boolean}$) of an item by index or $\text{ID}$. |
| **Delete Task** | Remove an element from the data structure. |
| **Interactive Menu** | Main program loop, $\text{switch/if-else}$ for function navigation. |

**Optional Extension:** Persist data to a file ($\text{CSV}$ or $\text{JSON}$) and load it on startup. (Practice basic $\text{I/O}$).

### Language-Specific Hints:

| Java | JavaScript ($\text{Node.js}$) | Go |
| :--- | :--- | :--- |
| Use **$\text{ArrayList<String>}$** or **$\text{ArrayList<TaskObject>}$** to store the items. | Use **$\text{Array}$** of $\text{Objects}$ ($\text{[{id: 1, task: '...', completed: false}]}$) to store the list. | Use a **$\text{Slice}$ of $\text{Structs}$** ($\text{[]Task}$) to store the list. |
| Utilize **$\text{Scanner}$** for console input. | Use the **$\text{readline}$** module for interactive $\text{CLI}$ input. | Use the **$\text{bufio}$** package for buffered console input ($\text{Scanner}$). |

---

## 2. Intermediate Level: Library Management Application

This exercise requires using **Object-Oriented Programming ($\text{OOP}$), handling more complex objects, and data searching/filtering**.

### Application: Book and User Management

| Feature | Learning Objective |
| :--- | :--- |
| **Object Design** | Create **$\mathbf{Classes/Structs}$** like $\mathbf{Book}$ ($\text{Title, Author, ISBN, Publication Year}$) and $\mathbf{User}$ ($\text{ID, Name, List of currently borrowed books}$). |
| **Add/Remove Books** | Manipulate a **$\mathbf{Collection}$** ($\text{List/Map}$) of $\mathbf{Book}$ objects. |
| **Search Books** | Filter data by $\text{Author}$ or $\text{ISBN}$. (Practice **Basic Search Algorithms**). |
| **Borrow/Return Functionality** | Update book status and $\mathbf{User}$'s borrowed list. Requires conditional logic ($\text{Is the book available?}$ $\text{Does the user exist?}$). |
| **Use Map/Dictionary** | Store books by $\text{ISBN}$ or users by $\text{ID}$ for efficient access. |

### Language-Specific Hints:

| Java | JavaScript ($\text{OOP}$ in $\text{ES6}$) | Go |
| :--- | :--- | :--- |
| Focus on **$\mathbf{Class}$ $\text{inheritance/interfaces}$** (optional) and the use of **$\mathbf{HashMap}$** for efficient lookups. | Use **$\mathbf{Classes}$** and the **$\mathbf{Map}$** data structure. Emphasize proper object encapsulation. | Define **$\mathbf{Structs}$** ($\text{Book, User}$) and use a **$\mathbf{map[string]Book}$** for quick $\text{ISBN}$ lookups. |
| Implement proper $\text{getters}$ and $\text{setters}$. | Use $\text{JSON.stringify}$ and $\text{JSON.parse}$ to practice serialization (optional). | Implement **$\mathbf{methods}$** on $\mathbf{Structs}$ (e.g., $\text{User.BorrowBook()}$) to simulate $\text{OOP}$. |

---

## 3. Advanced Level: Simple API Development

This exercise shifts to building a **Web Service** and practices **$\text{JSON}$ handling and basic $\text{Web}$ architecture**.

### Application: Recipe/Food Management API

The goal is to create a **Backend Server** that communicates over $\text{HTTP}$.

| Feature | Learning Objective |
| :--- | :--- |
| **Server Setup** | Use the standard $\text{HTTP}$ library/framework ($\text{Java Servlets/Spring Boot, Node.js/Express, Go std library/Gin}$). |
| **Endpoint Design** | Handle basic $\mathbf{HTTP}$ $\text{Methods}$ ($\text{CRUD}$): |
| | - $\text{POST /api/food}$ ($\text{Create}$) |
| | - $\text{GET /api/food}$ ($\text{Read All}$) |
| | - $\text{GET /api/food/{id}}$ ($\text{Read Detail}$) |
| | - $\text{PUT /api/food/{id}}$ ($\text{Update}$) |
| | - $\text{DELETE /api/food/{id}}$ ($\text{Delete}$) |
| **$\text{JSON}$ Handling** | **$\mathbf{Marshaling/Unmarshaling}$**: Convert between objects ($\text{Struct/Class}$) and $\text{JSON}$ format for request input ($\text{Request Body}$) and output ($\text{Response}$). |
| **Error Handling** | Return appropriate $\text{HTTP}$ status codes ($\text{200, 201, 400, 404, 500}$). |

**Optional Extension:** Connect to a **$\mathbf{SQLite}$** or **$\mathbf{PostgreSQL}$** database instead of in-memory storage. (Practice **$\mathbf{Database}$ $\text{Connectivity}$**).

### Language-Specific Hints:

| Java | JavaScript ($\text{Node.js}$) | Go |
| :--- | :--- | :--- |
| Use **$\text{Spring Boot}$** (recommended for ease) or $\text{JAX-RS}$ to quickly set up the REST API endpoints. | Use the **$\mathbf{Express}$** framework. Focus on middleware and routing. | Use the **$\mathbf{net/http}$** standard library or the **$\mathbf{Gin}$** framework. |
| Use **$\text{Jackson}$** or **$\text{Gson}$** for $\text{JSON}$ serialization/deserialization. | Use **$\text{body-parser}$** middleware to easily handle incoming $\text{JSON}$ requests. | Use the **$\mathbf{encoding/json}$** package for marshaling and unmarshaling between $\text{JSON}$ and $\mathbf{Structs}$. |
| Focus on $\mathbf{Dependency}$ $\mathbf{Injection}$ (if using Spring). | Practice **$\mathbf{async/await}$** for any simulated database operations. | Pay attention to **$\mathbf{goroutines}$** and **$\mathbf{concurrency}$** (optional, but a core Go feature). |
