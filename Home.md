# Booklyte API reference

This page is generated from JSDoc comments. Do not edit it manually.

## Modules

<dl>
<dt><a href="#module_app">app</a></dt>
<dd><p>Main application entry point for Booklyte
Configures Express server with middleware, routes, and error handling</p>
</dd>
<dt><a href="#module_env">env</a></dt>
<dd><p>This file contains the environment configuration for the application. It exports an object with various settings that can be used throughout the application. The settings include database connection details, API keys, and other environment-specific variables.</p>
</dd>
<dt><a href="#module_bookController">bookController</a></dt>
<dd><p>Controller for handling book-related operations.
Interfaces with HTTP requests and responses and uses the bookService
to perform operations on books.</p>
</dd>
<dt><a href="#module_libraryController">libraryController</a></dt>
<dd><p>Controller for handling library-related operations.
Interfaces with HTTP requests and responses and uses the libraryService
to perform operations on library books.</p>
</dd>
<dt><a href="#module_pageController">pageController</a></dt>
<dd><p>Controller for handling page-related requests.</p>
</dd>
<dt><a href="#module_reviewController">reviewController</a></dt>
<dd><p>Controller for handling review-related operations.
Interfaces with HTTP requests and responses and uses the reviewService
to perform operations on reviews.</p>
<p>Reviews are nested under library books with the following routes:
GET    /library/books/:id/review
POST   /library/books/:id/review
PATCH  /library/books/:id/review
DELETE /library/books/:id/review</p>
</dd>
<dt><a href="#module_db/pool">db/pool</a></dt>
<dd><p>PostgreSQL connection pool used by Booklyte.</p>
</dd>
<dt><a href="#module_openLibraryClient">openLibraryClient</a></dt>
<dd><p>Open Library API Client
Provides methods to interact with the Open Library API for searching books,
retrieving work and author details, and constructing cover image URLs.</p>
</dd>
<dt><a href="#module_openLibraryService">openLibraryService</a></dt>
<dd><p>This module provides functions to interact with the Open Library API.
It includes methods for searching books and retrieving detailed information about works.</p>
</dd>
<dt><a href="#module_middlewares/cache">middlewares/cache</a></dt>
<dd><p>Static asset caching middleware for Booklyte.
Provides caching configuration for static assets to improve performance.</p>
</dd>
<dt><a href="#module_middlewares/errorHandler">middlewares/errorHandler</a></dt>
<dd><p>Global error handler middleware for Booklyte.
Handles server errors and renders appropriate error responses.</p>
</dd>
<dt><a href="#module_middlewares">middlewares</a></dt>
<dd><p>Central export point for all Booklyte middleware.
Provides a convenient way to import all middleware functions.</p>
</dd>
<dt><a href="#module_middlewares/notFound">middlewares/notFound</a></dt>
<dd><p>404 Not Found error handler middleware for Booklyte.
Handles requests to undefined routes and renders a custom 404 error page.</p>
</dd>
<dt><a href="#module_authorRepository">authorRepository</a></dt>
<dd><p>This module provides functions to interact with the authors table in the database.</p>
</dd>
<dt><a href="#module_bookRepository">bookRepository</a></dt>
<dd><p>This module provides functions to interact with the books table in the database.</p>
</dd>
<dt><a href="#module_libraryRepository">libraryRepository</a></dt>
<dd><p>Handles library actions for a book for performing CRUD operations on the library table in the database.</p>
</dd>
<dt><a href="#module_reviewRepository">reviewRepository</a></dt>
<dd><p>This module provides functions to interact with the reviews table in the database.</p>
</dd>
<dt><a href="#module_bookRoutes">bookRoutes</a></dt>
<dd><p>Routes for book-related operations.</p>
</dd>
<dt><a href="#module_routes">routes</a></dt>
<dd><p>Central export point for all Booklyte routes.
Provides a convenient way to import all route handlers.</p>
</dd>
<dt><a href="#module_libraryRoutes">libraryRoutes</a></dt>
<dd><p>Routes for library-related operations.</p>
</dd>
<dt><a href="#module_page">page</a></dt>
<dd><p>Centralized route handler for all page related routes in the application.</p>
</dd>
<dt><a href="#module_reviewsRoutes">reviewsRoutes</a></dt>
<dd><p>Routes for review-related operations.
Reviews are nested under library books with the following routes:
GET    /library/books/:id/review
POST   /library/books/:id/review
PATCH  /library/books/:id/review
DELETE /library/books/:id/review</p>
<p>This router should be mounted at /library/books in the main application.</p>
</dd>
<dt><a href="#module_server">server</a></dt>
<dd><p>Server entry point for Booklyte
Initializes and starts the Express server</p>
</dd>
<dt><a href="#module_bookService">bookService</a></dt>
<dd><p>This module provides service functions for managing books in the database.
It acts as an intermediary between the controllers and the book repository.</p>
</dd>
<dt><a href="#module_libraryService">libraryService</a></dt>
<dd><p>This module provides service functions for managing library books in the database.
It acts as an intermediary between the controllers and the library repository.</p>
</dd>
<dt><a href="#module_reviewService">reviewService</a></dt>
<dd><p>This module provides service functions for managing reviews in the database.
It acts as an intermediary between the controllers and the review repository.</p>
</dd>
<dt><a href="#module_errorHandler">errorHandler</a></dt>
<dd><p>Handles service errors in a centralized manner.</p>
</dd>
<dt><a href="#module_validationHandler">validationHandler</a></dt>
<dd><p>This file contains utility functions that can be used throughout the application.</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#formatPublishedDate">formatPublishedDate(dateString)</a> ⇒ <code>string</code></dt>
<dd><p>Format published date to be human-readable
Handles various date formats and formats them appropriately</p>
</dd>
<dt><a href="#initFlashMessages">initFlashMessages()</a></dt>
<dd><p>Flash message dismissal functionality
Handles the dismissal of flash messages when the dismiss button is clicked</p>
</dd>
<dt><a href="#initFormValidation">initFormValidation()</a></dt>
<dd><p>Form validation module
Provides client-side form validation for HTMX forms</p>
</dd>
<dt><a href="#initHtmxFeedback">initHtmxFeedback()</a></dt>
<dd><p>Makes failed HTMX requests visible in the shared flash-message region.</p>
</dd>
<dt><a href="#initHtmxRedirect">initHtmxRedirect()</a></dt>
<dd><p>HTMX redirect functionality
Handles redirect after successful HTMX requests for forms with redirect-on-success class</p>
</dd>
<dt><a href="#initImageFallback">initImageFallback()</a></dt>
<dd><p>Image fallback functionality
Handles fallback images for book covers when the original image fails to load</p>
</dd>
<dt><a href="#initLibrarySearch">initLibrarySearch()</a></dt>
<dd><p>Filters the rendered library list without a network request.</p>
</dd>
<dt><a href="#initMobileNavigation">initMobileNavigation()</a></dt>
<dd><p>Mobile navigation toggle functionality
Handles the mobile navigation menu toggle, close on outside click, and close on link click</p>
</dd>
<dt><a href="#initThemeToggle">initThemeToggle()</a></dt>
<dd><p>Theme toggle module
Handles switching between light and dark modes</p>
</dd>
</dl>

<a name="module_app"></a>

## app
Main application entry point for Booklyte
Configures Express server with middleware, routes, and error handling


* [app](#module_app)
    * [module.exports](#exp_module_app--module.exports) ⏏
        * [~app](#module_app--module.exports..app) : <code>Object</code>

<a name="exp_module_app--module.exports"></a>

### module.exports ⏏
Export the Express application instance
This allows for testing and flexible server initialization

**Kind**: Exported member  
<a name="module_app--module.exports..app"></a>

#### module.exports~app : <code>Object</code>
Express application instance

**Kind**: inner constant of [<code>module.exports</code>](#exp_module_app--module.exports)  
<a name="module_env"></a>

## env
This file contains the environment configuration for the application. It exports an object with various settings that can be used throughout the application. The settings include database connection details, API keys, and other environment-specific variables.

<a name="module_bookController"></a>

## bookController
Controller for handling book-related operations.
Interfaces with HTTP requests and responses and uses the bookService
to perform operations on books.


* [bookController](#module_bookController)
    * _static_
        * [.getAllBooks(req, res, next)](#module_bookController.getAllBooks)
        * [.getBookCard(req, res, next)](#module_bookController.getBookCard)
        * [.getBookById(req, res, next)](#module_bookController.getBookById)
        * [.showCreateBookForm(req, res)](#module_bookController.showCreateBookForm)
        * [.createBook(req, res, next)](#module_bookController.createBook)
        * [.showEditBookForm(req, res, next)](#module_bookController.showEditBookForm)
        * [.updateBook(req, res, next)](#module_bookController.updateBook)
        * [.patchBook(req, res, next)](#module_bookController.patchBook)
        * [.deleteBook(req, res, next)](#module_bookController.deleteBook)
        * [.searchExternalBooks(req, res, next)](#module_bookController.searchExternalBooks) ⇒ <code>Promise.&lt;void&gt;</code>
        * [.importBook(req, res, next)](#module_bookController.importBook) ⇒ <code>Promise.&lt;void&gt;</code>
    * _inner_
        * [~bookNotFound(req, id, res)](#module_bookController..bookNotFound) ⇒ <code>\*</code>

<a name="module_bookController.getAllBooks"></a>

### bookController.getAllBooks(req, res, next)
Retrieves all books and renders the books index page.

**Kind**: static method of [<code>bookController</code>](#module_bookController)  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>Object</code> | The HTTP request object. |
| res | <code>Object</code> | The HTTP response object. |
| next | <code>function</code> | Express middleware function used to pass errors. |

<a name="module_bookController.getBookCard"></a>

### bookController.getBookCard(req, res, next)
Returns a single book card HTML for HTMX refresh.

**Kind**: static method of [<code>bookController</code>](#module_bookController)  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>Object</code> | The HTTP request object. |
| res | <code>Object</code> | The HTTP response object. |
| next | <code>function</code> | Express middleware function used to pass errors. |

<a name="module_bookController.getBookById"></a>

### bookController.getBookById(req, res, next)
Retrieves a book by its ID and renders the book details page.

**Kind**: static method of [<code>bookController</code>](#module_bookController)  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>Object</code> | The HTTP request object. |
| res | <code>Object</code> | The HTTP response object. |
| next | <code>function</code> | Express middleware function used to pass errors. |

<a name="module_bookController.showCreateBookForm"></a>

### bookController.showCreateBookForm(req, res)
Renders the form for creating a new book.

**Kind**: static method of [<code>bookController</code>](#module_bookController)  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>Object</code> | The HTTP request object. |
| res | <code>Object</code> | The HTTP response object. |

<a name="module_bookController.createBook"></a>

### bookController.createBook(req, res, next)
Creates a new book and redirects to the newly created book.
Expects req.body to contain book properties and optionally an authors array:
{
  openlibrary_id: string,
  title: string,
  description: string,
  cover_url: string,
  published_date: string,
  authors: [{ openlibrary_id: string, name: string }]
}

**Kind**: static method of [<code>bookController</code>](#module_bookController)  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>Object</code> | The HTTP request object. |
| res | <code>Object</code> | The HTTP response object. |
| next | <code>function</code> | Express middleware function used to pass errors. |

<a name="module_bookController.showEditBookForm"></a>

### bookController.showEditBookForm(req, res, next)
Renders the form for editing an existing book.

**Kind**: static method of [<code>bookController</code>](#module_bookController)  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>Object</code> | The HTTP request object. |
| res | <code>Object</code> | The HTTP response object. |
| next | <code>function</code> | Express middleware function used to pass errors. |

<a name="module_bookController.updateBook"></a>

### bookController.updateBook(req, res, next)
Completely updates an existing book and redirects to its details page.

**Kind**: static method of [<code>bookController</code>](#module_bookController)  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>Object</code> | The HTTP request object. |
| res | <code>Object</code> | The HTTP response object. |
| next | <code>function</code> | Express middleware function used to pass errors. |

<a name="module_bookController.patchBook"></a>

### bookController.patchBook(req, res, next)
Partially updates an existing book and redirects to its details page.

**Kind**: static method of [<code>bookController</code>](#module_bookController)  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>Object</code> | The HTTP request object. |
| res | <code>Object</code> | The HTTP response object. |
| next | <code>function</code> | Express middleware function used to pass errors. |

<a name="module_bookController.deleteBook"></a>

### bookController.deleteBook(req, res, next)
Deletes an existing book and redirects to the books index page.

**Kind**: static method of [<code>bookController</code>](#module_bookController)  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>Object</code> | The HTTP request object. |
| res | <code>Object</code> | The HTTP response object. |
| next | <code>function</code> | Express middleware function used to pass errors. |

<a name="module_bookController.searchExternalBooks"></a>

### bookController.searchExternalBooks(req, res, next) ⇒ <code>Promise.&lt;void&gt;</code>
Searches for books in the external Open Library database and renders the search results page.

**Kind**: static method of [<code>bookController</code>](#module_bookController)  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>Object</code> | The HTTP request object. |
| res | <code>Object</code> | The HTTP response object. |
| next | <code>function</code> | Express middleware function used to pass errors. |

<a name="module_bookController.importBook"></a>

### bookController.importBook(req, res, next) ⇒ <code>Promise.&lt;void&gt;</code>
Imports a book from the external Open Library database and redirects to the newly created book.

**Kind**: static method of [<code>bookController</code>](#module_bookController)  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>Object</code> | The HTTP request object. |
| res | <code>Object</code> | The HTTP response object. |
| next | <code>function</code> | Express middleware function used to pass errors. |

<a name="module_bookController..bookNotFound"></a>

### bookController~bookNotFound(req, id, res) ⇒ <code>\*</code>
Handles the case when a book is not found.

**Kind**: inner method of [<code>bookController</code>](#module_bookController)  
**Returns**: <code>\*</code> - Redirects to the books index page with an error flash message.  

| Param | Description |
| --- | --- |
| req | The HTTP request object. |
| id | The ID of the book that was not found. |
| res | The HTTP response object. |

<a name="module_libraryController"></a>

## libraryController
Controller for handling library-related operations.
Interfaces with HTTP requests and responses and uses the libraryService
to perform operations on library books.


* [libraryController](#module_libraryController)
    * _static_
        * [.getAllLibraryBooks(req, res, next)](#module_libraryController.getAllLibraryBooks)
        * [.getLibraryBookById(req, res, next)](#module_libraryController.getLibraryBookById)
        * [.addBookToLibrary(req, res, next)](#module_libraryController.addBookToLibrary)
        * [.showEditLibraryBookForm(req, res, next)](#module_libraryController.showEditLibraryBookForm)
        * [.putLibraryBook(req, res, next)](#module_libraryController.putLibraryBook)
        * [.patchLibraryBook(req, res, next)](#module_libraryController.patchLibraryBook)
        * [.removeBookFromLibrary(req, res, next)](#module_libraryController.removeBookFromLibrary)
        * [.displayNewLibraryBook(req, res)](#module_libraryController.displayNewLibraryBook)
        * [.validateBookId(req, res)](#module_libraryController.validateBookId)
    * _inner_
        * [~libraryBookNotFound(req, id, res)](#module_libraryController..libraryBookNotFound) ⇒ <code>\*</code>

<a name="module_libraryController.getAllLibraryBooks"></a>

### libraryController.getAllLibraryBooks(req, res, next)
Retrieves all library books and renders the library index page.

**Kind**: static method of [<code>libraryController</code>](#module_libraryController)  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>Object</code> | The HTTP request object. |
| res | <code>Object</code> | The HTTP response object. |
| next | <code>function</code> | Express middleware function used to pass errors. |

<a name="module_libraryController.getLibraryBookById"></a>

### libraryController.getLibraryBookById(req, res, next)
Retrieves a library book by its ID and renders the library book details page.

**Kind**: static method of [<code>libraryController</code>](#module_libraryController)  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>Object</code> | The HTTP request object. |
| res | <code>Object</code> | The HTTP response object. |
| next | <code>function</code> | Express middleware function used to pass errors. |

<a name="module_libraryController.addBookToLibrary"></a>

### libraryController.addBookToLibrary(req, res, next)
Adds a book to the library and redirects to the library index page.
Expects req.body to contain:
{
  book_id: number,
  status: string
}

**Kind**: static method of [<code>libraryController</code>](#module_libraryController)  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>Object</code> | The HTTP request object. |
| res | <code>Object</code> | The HTTP response object. |
| next | <code>function</code> | Express middleware function used to pass errors. |

<a name="module_libraryController.showEditLibraryBookForm"></a>

### libraryController.showEditLibraryBookForm(req, res, next)
Renders the form for editing an existing library book.

**Kind**: static method of [<code>libraryController</code>](#module_libraryController)  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>Object</code> | The HTTP request object. |
| res | <code>Object</code> | The HTTP response object. |
| next | <code>function</code> | Express middleware function used to pass errors. |

<a name="module_libraryController.putLibraryBook"></a>

### libraryController.putLibraryBook(req, res, next)
Completely updates a library book and redirects to its details page.

**Kind**: static method of [<code>libraryController</code>](#module_libraryController)  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>Object</code> | The HTTP request object. |
| res | <code>Object</code> | The HTTP response object. |
| next | <code>function</code> | Express middleware function used to pass errors. |

<a name="module_libraryController.patchLibraryBook"></a>

### libraryController.patchLibraryBook(req, res, next)
Partially updates a library book and redirects to its details page.

**Kind**: static method of [<code>libraryController</code>](#module_libraryController)  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>Object</code> | The HTTP request object. |
| res | <code>Object</code> | The HTTP response object. |
| next | <code>function</code> | Express middleware function used to pass errors. |

<a name="module_libraryController.removeBookFromLibrary"></a>

### libraryController.removeBookFromLibrary(req, res, next)
Removes a book from the library and redirects to the library index page.

**Kind**: static method of [<code>libraryController</code>](#module_libraryController)  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>Object</code> | The HTTP request object. |
| res | <code>Object</code> | The HTTP response object. |
| next | <code>function</code> | Express middleware function used to pass errors. |

<a name="module_libraryController.displayNewLibraryBook"></a>

### libraryController.displayNewLibraryBook(req, res)
Renders the form for adding a new book to the library.

**Kind**: static method of [<code>libraryController</code>](#module_libraryController)  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>Object</code> | The HTTP request object. |
| res | <code>Object</code> | The HTTP response object. |

<a name="module_libraryController.validateBookId"></a>

### libraryController.validateBookId(req, res)
Validates if a book ID exists in the database.

**Kind**: static method of [<code>libraryController</code>](#module_libraryController)  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>Object</code> | The HTTP request object. |
| res | <code>Object</code> | The HTTP response object. |

<a name="module_libraryController..libraryBookNotFound"></a>

### libraryController~libraryBookNotFound(req, id, res) ⇒ <code>\*</code>
Handles the case when a library book is not found.

**Kind**: inner method of [<code>libraryController</code>](#module_libraryController)  
**Returns**: <code>\*</code> - Redirects to the library index page with an error flash message.  

| Param | Description |
| --- | --- |
| req | The HTTP request object. |
| id | The ID of the library book that was not found. |
| res | The HTTP response object. |

<a name="module_pageController"></a>

## pageController
Controller for handling page-related requests.

<a name="module_reviewController"></a>

## reviewController
Controller for handling review-related operations.
Interfaces with HTTP requests and responses and uses the reviewService
to perform operations on reviews.

Reviews are nested under library books with the following routes:
GET    /library/books/:id/review
POST   /library/books/:id/review
PATCH  /library/books/:id/review
DELETE /library/books/:id/review


* [reviewController](#module_reviewController)
    * _static_
        * [.getReviewByLibraryBookId(req, res, next)](#module_reviewController.getReviewByLibraryBookId)
        * [.createReview(req, res, next)](#module_reviewController.createReview)
        * [.updateReview(req, res, next)](#module_reviewController.updateReview)
        * [.deleteReview(req, res, next)](#module_reviewController.deleteReview)
    * _inner_
        * [~reviewNotFound(req, id, res)](#module_reviewController..reviewNotFound) ⇒ <code>\*</code>
        * [~handleServiceErrorResponse(id, serviceResponse, req, res)](#module_reviewController..handleServiceErrorResponse) ⇒ <code>boolean</code>

<a name="module_reviewController.getReviewByLibraryBookId"></a>

### reviewController.getReviewByLibraryBookId(req, res, next)
Retrieves a review by its library book ID and renders the review form.
GET /library/books/:id/review

**Kind**: static method of [<code>reviewController</code>](#module_reviewController)  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>Object</code> | The HTTP request object. |
| res | <code>Object</code> | The HTTP response object. |
| next | <code>function</code> | Express middleware function used to pass errors. |

<a name="module_reviewController.createReview"></a>

### reviewController.createReview(req, res, next)
Creates a new review for a library book and redirects to the library book page.
POST /library/books/:id/review
Expects req.body to contain:
{
  rating: number (0-5),
  review_text: string
}

**Kind**: static method of [<code>reviewController</code>](#module_reviewController)  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>Object</code> | The HTTP request object. |
| res | <code>Object</code> | The HTTP response object. |
| next | <code>function</code> | Express middleware function used to pass errors. |

<a name="module_reviewController.updateReview"></a>

### reviewController.updateReview(req, res, next)
Updates an existing review for a library book and redirects to the library book page.
PATCH /library/books/:id/review
Expects req.body to contain:
{
  rating: number (0-5),
  review_text: string
}

**Kind**: static method of [<code>reviewController</code>](#module_reviewController)  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>Object</code> | The HTTP request object. |
| res | <code>Object</code> | The HTTP response object. |
| next | <code>function</code> | Express middleware function used to pass errors. |

<a name="module_reviewController.deleteReview"></a>

### reviewController.deleteReview(req, res, next)
Deletes a review for a library book and redirects to the library book page.
DELETE /library/books/:id/review

**Kind**: static method of [<code>reviewController</code>](#module_reviewController)  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>Object</code> | The HTTP request object. |
| res | <code>Object</code> | The HTTP response object. |
| next | <code>function</code> | Express middleware function used to pass errors. |

<a name="module_reviewController..reviewNotFound"></a>

### reviewController~reviewNotFound(req, id, res) ⇒ <code>\*</code>
Handles the case when a review is not found.

**Kind**: inner method of [<code>reviewController</code>](#module_reviewController)  
**Returns**: <code>\*</code> - Redirects to the library book page with an error flash message.  

| Param | Description |
| --- | --- |
| req | The HTTP request object. |
| id | The ID of the library book that was not found. |
| res | The HTTP response object. |

<a name="module_reviewController..handleServiceErrorResponse"></a>

### reviewController~handleServiceErrorResponse(id, serviceResponse, req, res) ⇒ <code>boolean</code>
Handles service error responses by checking if the service response indicates failure.
If so, it flashes an error message and redirects to the library book page.

**Kind**: inner method of [<code>reviewController</code>](#module_reviewController)  
**Returns**: <code>boolean</code> - - Returns true if error was handled (redirect sent), false otherwise.  

| Param | Description |
| --- | --- |
| id | The ID of the library book associated with the review. |
| serviceResponse | The response object returned from the service layer. |
| req | The HTTP request object. |
| res | The HTTP response object. |

<a name="module_db/pool"></a>

## db/pool
PostgreSQL connection pool used by Booklyte.

<a name="module_db/pool..pool"></a>

### db/pool~pool : <code>Pool</code>
Application database connection pool.

**Kind**: inner constant of [<code>db/pool</code>](#module_db/pool)  
<a name="module_openLibraryClient"></a>

## openLibraryClient
Open Library API Client
Provides methods to interact with the Open Library API for searching books,
retrieving work and author details, and constructing cover image URLs.


* [openLibraryClient](#module_openLibraryClient)
    * _static_
        * [.searchBooks(query, [limit])](#module_openLibraryClient.searchBooks) ⇒ <code>Promise.&lt;{docs: Array}&gt;</code>
        * [.getWork(openLibraryId)](#module_openLibraryClient.getWork) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.getAuthor(authorKeyOrId)](#module_openLibraryClient.getAuthor) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.buildCoverUrl(coverId, [baseUrl], [size])](#module_openLibraryClient.buildCoverUrl) ⇒ <code>string</code> \| <code>null</code>
    * _inner_
        * [~client](#module_openLibraryClient..client) : <code>Object</code>

<a name="module_openLibraryClient.searchBooks"></a>

### openLibraryClient.searchBooks(query, [limit]) ⇒ <code>Promise.&lt;{docs: Array}&gt;</code>
Searches for books in the Open Library database.

**Kind**: static method of [<code>openLibraryClient</code>](#module_openLibraryClient)  
**Returns**: <code>Promise.&lt;{docs: Array}&gt;</code> - The search results containing book documents.  
**Throws**:

- <code>Error</code> If the API request fails.


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| query | <code>string</code> |  | The search query string. |
| [limit] | <code>number</code> | <code>20</code> | Maximum number of results to return. |

<a name="module_openLibraryClient.getWork"></a>

### openLibraryClient.getWork(openLibraryId) ⇒ <code>Promise.&lt;Object&gt;</code>
Retrieves detailed information about a specific work from Open Library.

**Kind**: static method of [<code>openLibraryClient</code>](#module_openLibraryClient)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - The work details including title, description, covers, and authors.  
**Throws**:

- <code>Error</code> If the work is not found or the API request fails.


| Param | Type | Description |
| --- | --- | --- |
| openLibraryId | <code>string</code> \| <code>number</code> | The Open Library work ID or key. |

<a name="module_openLibraryClient.getAuthor"></a>

### openLibraryClient.getAuthor(authorKeyOrId) ⇒ <code>Promise.&lt;Object&gt;</code>
Retrieves detailed information about a specific author from Open Library.

**Kind**: static method of [<code>openLibraryClient</code>](#module_openLibraryClient)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - The author details including name and bio.  
**Throws**:

- <code>Error</code> If the author is not found or the API request fails.


| Param | Type | Description |
| --- | --- | --- |
| authorKeyOrId | <code>string</code> \| <code>number</code> | The Open Library author key or ID. |

<a name="module_openLibraryClient.buildCoverUrl"></a>

### openLibraryClient.buildCoverUrl(coverId, [baseUrl], [size]) ⇒ <code>string</code> \| <code>null</code>
Builds a cover URL from a cover ID using a template pattern.

**Kind**: static method of [<code>openLibraryClient</code>](#module_openLibraryClient)  
**Returns**: <code>string</code> \| <code>null</code> - The complete cover URL, or null if coverId is invalid.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| coverId | <code>string</code> \| <code>number</code> \| <code>null</code> \| <code>undefined</code> |  | The cover ID. |
| [baseUrl] | <code>string</code> | <code>&quot;\&quot;https://covers.openlibrary.org/b/id\&quot;&quot;</code> | The base URL for the cover service. |
| [size] | <code>string</code> | <code>&quot;\&quot;L\&quot;&quot;</code> | The image size (S, M, or L). |

<a name="module_openLibraryClient..client"></a>

### openLibraryClient~client : <code>Object</code>
Axios client configured for Open Library API.

**Kind**: inner constant of [<code>openLibraryClient</code>](#module_openLibraryClient)  
<a name="module_openLibraryService"></a>

## openLibraryService
This module provides functions to interact with the Open Library API.
It includes methods for searching books and retrieving detailed information about works.


* [openLibraryService](#module_openLibraryService)
    * [.searchExternalBooks(query, limit)](#module_openLibraryService.searchExternalBooks) ⇒ <code>Promise.&lt;Array.&lt;Object&gt;&gt;</code>
    * [.getWorkDetails(openLibraryId)](#module_openLibraryService.getWorkDetails) ⇒ <code>Promise.&lt;{openlibrary\_id: (string\|null), title: (string\|null), description: (string\|null), cover\_url: (string\|null), published\_date: (string\|null), authors: Array.&lt;{openlibrary\_id: (string\|null), name: (string\|null)}&gt;}&gt;</code>

<a name="module_openLibraryService.searchExternalBooks"></a>

### openLibraryService.searchExternalBooks(query, limit) ⇒ <code>Promise.&lt;Array.&lt;Object&gt;&gt;</code>
Searches for books in the Open Library database and normalizes the response.

**Kind**: static method of [<code>openLibraryService</code>](#module_openLibraryService)  
**Returns**: <code>Promise.&lt;Array.&lt;Object&gt;&gt;</code> - Each object in the array contains the following fields:
  - `openlibrary_id`: The normalized Open Library ID of the book.
  - `title`: The title of the book.
  - `description`: A brief description or subtitle of the book.
  - `cover_url`: URL to the book's cover image, if available.
  - `published_date`: The year the book was first published, as a string.
  - `authors`: An array of author objects, each containing:
  - `openlibrary_id`: The normalized Open Library ID of the author.
   - `name`: The name of the author.
  Array of normalized book objects with standard fields.  
**Throws**:

- <code>Error</code> If the API request fails.


| Param | Type | Description |
| --- | --- | --- |
| query | <code>string</code> | The search query string. |
| limit | <code>number</code> | Maximum number of results to return. |

<a name="module_openLibraryService.getWorkDetails"></a>

### openLibraryService.getWorkDetails(openLibraryId) ⇒ <code>Promise.&lt;{openlibrary\_id: (string\|null), title: (string\|null), description: (string\|null), cover\_url: (string\|null), published\_date: (string\|null), authors: Array.&lt;{openlibrary\_id: (string\|null), name: (string\|null)}&gt;}&gt;</code>
Retrieves detailed information about a specific work including author details.

**Kind**: static method of [<code>openLibraryService</code>](#module_openLibraryService)  
**Returns**: <code>Promise.&lt;{openlibrary\_id: (string\|null), title: (string\|null), description: (string\|null), cover\_url: (string\|null), published\_date: (string\|null), authors: Array.&lt;{openlibrary\_id: (string\|null), name: (string\|null)}&gt;}&gt;</code> - The normalized work details with authors.  
**Throws**:

- <code>Error</code> If the work is not found or the API request fails.


| Param | Type | Description |
| --- | --- | --- |
| openLibraryId | <code>string</code> \| <code>number</code> | The Open Library work ID or key. |

<a name="module_middlewares/cache"></a>

## middlewares/cache
Static asset caching middleware for Booklyte.
Provides caching configuration for static assets to improve performance.

<a name="module_middlewares/cache..cacheMiddleware"></a>

### middlewares/cache~cacheMiddleware(maxAge) ⇒ <code>function</code>
Middleware to configure static asset caching.
Sets appropriate cache headers for static assets.

**Kind**: inner method of [<code>middlewares/cache</code>](#module_middlewares/cache)  
**Returns**: <code>function</code> - Express middleware function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| maxAge | <code>string</code> | <code>&quot;30d&quot;</code> | Cache duration (e.g., "30d", "1h") |

<a name="module_middlewares/errorHandler"></a>

## middlewares/errorHandler
Global error handler middleware for Booklyte.
Handles server errors and renders appropriate error responses.

<a name="module_middlewares/errorHandler..errorHandler"></a>

### middlewares/errorHandler~errorHandler(err, req, res, next)
Middleware to handle global errors.
Logs the error and renders an HTML error page.

**Kind**: inner method of [<code>middlewares/errorHandler</code>](#module_middlewares/errorHandler)  

| Param | Type | Description |
| --- | --- | --- |
| err | <code>Error</code> | Error object |
| req | <code>Object</code> | Express request object |
| res | <code>Object</code> | Express response object |
| next | <code>function</code> | Express next middleware function |

<a name="module_middlewares"></a>

## middlewares
Central export point for all Booklyte middleware.
Provides a convenient way to import all middleware functions.

<a name="module_middlewares/notFound"></a>

## middlewares/notFound
404 Not Found error handler middleware for Booklyte.
Handles requests to undefined routes and renders a custom 404 error page.

<a name="module_middlewares/notFound..notFoundHandler"></a>

### middlewares/notFound~notFoundHandler(req, res)
Middleware to handle 404 Not Found errors.
Logs the invalid request and renders the 404 error page.

**Kind**: inner method of [<code>middlewares/notFound</code>](#module_middlewares/notFound)  

| Param | Type | Description |
| --- | --- | --- |
| req | <code>Object</code> | Express request object |
| res | <code>Object</code> | Express response object |

<a name="module_authorRepository"></a>

## authorRepository
This module provides functions to interact with the authors table in the database.


* [authorRepository](#module_authorRepository)
    * [.findByOpenLibraryId(openLibraryId)](#module_authorRepository.findByOpenLibraryId) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
    * [.createAuthor(author)](#module_authorRepository.createAuthor) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.getAuthorsByBookId(bookId)](#module_authorRepository.getAuthorsByBookId) ⇒ <code>Promise.&lt;Array&gt;</code>
    * [.getAuthorById(id)](#module_authorRepository.getAuthorById) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
    * [.updateAuthor(id, author)](#module_authorRepository.updateAuthor) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
    * [.associateAuthorWithBook(authorId, bookId)](#module_authorRepository.associateAuthorWithBook) ⇒ <code>Promise.&lt;void&gt;</code>
    * [.getAllAuthors()](#module_authorRepository.getAllAuthors) ⇒ <code>Promise.&lt;Array&gt;</code>

<a name="module_authorRepository.findByOpenLibraryId"></a>

### authorRepository.findByOpenLibraryId(openLibraryId) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
Finds an author by their Open Library ID.

**Kind**: static method of [<code>authorRepository</code>](#module_authorRepository)  
**Returns**: <code>Promise.&lt;(Object\|null)&gt;</code> - A promise that resolves to the author object if found, or null if not found.  

| Param | Type | Description |
| --- | --- | --- |
| openLibraryId | <code>string</code> | The Open Library ID of the author to find. |

<a name="module_authorRepository.createAuthor"></a>

### authorRepository.createAuthor(author) ⇒ <code>Promise.&lt;Object&gt;</code>
Creates a new author in the database.

**Kind**: static method of [<code>authorRepository</code>](#module_authorRepository)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - A promise that resolves to the created author object.  

| Param | Type | Description |
| --- | --- | --- |
| author | <code>Object</code> | The author object to create. |
| author.openlibrary_id | <code>string</code> | The Open Library ID of the author. |
| author.name | <code>string</code> | The name of the author. |

<a name="module_authorRepository.getAuthorsByBookId"></a>

### authorRepository.getAuthorsByBookId(bookId) ⇒ <code>Promise.&lt;Array&gt;</code>
Retrieves all authors for a specific book by the book's ID.

**Kind**: static method of [<code>authorRepository</code>](#module_authorRepository)  
**Returns**: <code>Promise.&lt;Array&gt;</code> - A promise that resolves to an array of author objects.  

| Param | Type | Description |
| --- | --- | --- |
| bookId | <code>number</code> | The ID of the book to get authors for. |

<a name="module_authorRepository.getAuthorById"></a>

### authorRepository.getAuthorById(id) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
Retrieves an author by their ID from the database.

**Kind**: static method of [<code>authorRepository</code>](#module_authorRepository)  
**Returns**: <code>Promise.&lt;(Object\|null)&gt;</code> - A promise that resolves to the author object if found, or null if not found.  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>number</code> | The ID of the author to retrieve. |

<a name="module_authorRepository.updateAuthor"></a>

### authorRepository.updateAuthor(id, author) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
Updates an existing author in the database.

**Kind**: static method of [<code>authorRepository</code>](#module_authorRepository)  
**Returns**: <code>Promise.&lt;(Object\|null)&gt;</code> - A promise that resolves to the updated author object if successful, or null if not found.  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>number</code> | The ID of the author to update. |
| author | <code>Object</code> | The author object with updated properties. |

<a name="module_authorRepository.associateAuthorWithBook"></a>

### authorRepository.associateAuthorWithBook(authorId, bookId) ⇒ <code>Promise.&lt;void&gt;</code>
Associates an author with a book in the book_authors table. Gracefully handles errors and logs them for debugging purposes.

**Kind**: static method of [<code>authorRepository</code>](#module_authorRepository)  

| Param | Type | Description |
| --- | --- | --- |
| authorId | <code>number</code> | The ID of the author to associate. |
| bookId | <code>number</code> | The ID of the book to associate. |

<a name="module_authorRepository.getAllAuthors"></a>

### authorRepository.getAllAuthors() ⇒ <code>Promise.&lt;Array&gt;</code>
Retrieves all authors from the database.

**Kind**: static method of [<code>authorRepository</code>](#module_authorRepository)  
**Returns**: <code>Promise.&lt;Array&gt;</code> - A promise that resolves to an array of author objects.  
<a name="module_bookRepository"></a>

## bookRepository
This module provides functions to interact with the books table in the database.


* [bookRepository](#module_bookRepository)
    * [.getAllBooks()](#module_bookRepository.getAllBooks) ⇒ <code>Promise.&lt;Array&gt;</code>
    * [.getBookById(id, byOpenLibraryId)](#module_bookRepository.getBookById) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
    * [.createBook(book)](#module_bookRepository.createBook) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.putBook(id, book)](#module_bookRepository.putBook) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
    * [.patchBook(id, book)](#module_bookRepository.patchBook) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
    * [.deleteBook(book_id, client)](#module_bookRepository.deleteBook) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>

<a name="module_bookRepository.getAllBooks"></a>

### bookRepository.getAllBooks() ⇒ <code>Promise.&lt;Array&gt;</code>
Retrieves all books from the database, including their authors.

**Kind**: static method of [<code>bookRepository</code>](#module_bookRepository)  
**Returns**: <code>Promise.&lt;Array&gt;</code> - A promise that resolves to an array of book objects with authors.  
<a name="module_bookRepository.getBookById"></a>

### bookRepository.getBookById(id, byOpenLibraryId) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
Retrieves a book by its ID from the database, including its authors.

**Kind**: static method of [<code>bookRepository</code>](#module_bookRepository)  
**Returns**: <code>Promise.&lt;(Object\|null)&gt;</code> - A promise that resolves to the book object with authors if found, or null if not found.  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>number</code> | The ID of the book to retrieve. |
| byOpenLibraryId | <code>boolean</code> | Whether to retrieve the book by its Open Library ID. |

<a name="module_bookRepository.createBook"></a>

### bookRepository.createBook(book) ⇒ <code>Promise.&lt;Object&gt;</code>
Creates a new book in the database.

**Kind**: static method of [<code>bookRepository</code>](#module_bookRepository)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - A promise that resolves to the created book object.  

| Param | Type | Description |
| --- | --- | --- |
| book | <code>Object</code> | The book object to create. |
| book.openlibrary_id | <code>string</code> | The Open Library ID of the book. |
| book.title | <code>string</code> | The title of the book. |
| book.description | <code>string</code> | The description of the book. |
| book.cover_url | <code>string</code> | The URL of the book's cover image. |
| book.published_date | <code>string</code> | The published date of the book. |

<a name="module_bookRepository.putBook"></a>

### bookRepository.putBook(id, book) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
Completely updates an existing book in the database.

**Kind**: static method of [<code>bookRepository</code>](#module_bookRepository)  
**Returns**: <code>Promise.&lt;(Object\|null)&gt;</code> - A promise that resolves to the updated book object if found, or null if not found.  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>number</code> | The ID of the book to update. |
| book | <code>Object</code> | The book object with updated properties. |
| book.openlibrary_id | <code>string</code> | The Open Library ID of the book. |
| book.title | <code>string</code> | The title of the book. |
| book.description | <code>string</code> | The description of the book. |
| book.cover_url | <code>string</code> | The URL of the book's cover image. |
| book.published_date | <code>string</code> | The published date of the book. |

<a name="module_bookRepository.patchBook"></a>

### bookRepository.patchBook(id, book) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
Partially updates an existing book in the database.

**Kind**: static method of [<code>bookRepository</code>](#module_bookRepository)  
**Returns**: <code>Promise.&lt;(Object\|null)&gt;</code> - A promise that resolves to the updated book object if found, or null if not found.  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>number</code> | The ID of the book to update. |
| book | <code>Object</code> | The book object with updated properties. |

<a name="module_bookRepository.deleteBook"></a>

### bookRepository.deleteBook(book_id, client) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
Deletes a book from the database.

**Kind**: static method of [<code>bookRepository</code>](#module_bookRepository)  
**Returns**: <code>Promise.&lt;(Object\|null)&gt;</code> - A promise that resolves to the deleted book object if found, or null if not found.  

| Param | Type | Description |
| --- | --- | --- |
| book_id | <code>number</code> | The ID of the book to delete. |
| client | <code>Object</code> | Optional database client for transactions. |

<a name="module_libraryRepository"></a>

## libraryRepository
Handles library actions for a book for performing CRUD operations on the library table in the database.


* [libraryRepository](#module_libraryRepository)
    * [.getLibraryBooks()](#module_libraryRepository.getLibraryBooks) ⇒ <code>Promise.&lt;Array&gt;</code>
    * [.isBookInLibrary(bookId)](#module_libraryRepository.isBookInLibrary) ⇒ <code>Promise.&lt;boolean&gt;</code>
    * [.getLibraryBookById(id)](#module_libraryRepository.getLibraryBookById) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
    * [.addBookToLibrary(bookId, status)](#module_libraryRepository.addBookToLibrary) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.putLibraryBook(id, updates)](#module_libraryRepository.putLibraryBook) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
    * [.patchLibraryBook(id, updates)](#module_libraryRepository.patchLibraryBook) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
    * [.removeBookFromLibrary(id)](#module_libraryRepository.removeBookFromLibrary) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>

<a name="module_libraryRepository.getLibraryBooks"></a>

### libraryRepository.getLibraryBooks() ⇒ <code>Promise.&lt;Array&gt;</code>
Retrieves all library books from the database.
Uses a SQL query to join the library_books, books, book_authors, and authors tables to get the necessary information.

**Kind**: static method of [<code>libraryRepository</code>](#module_libraryRepository)  
**Returns**: <code>Promise.&lt;Array&gt;</code> - A promise that resolves to an array of library book objects.  
<a name="module_libraryRepository.isBookInLibrary"></a>

### libraryRepository.isBookInLibrary(bookId) ⇒ <code>Promise.&lt;boolean&gt;</code>
Checks if a book is already in the library.

**Kind**: static method of [<code>libraryRepository</code>](#module_libraryRepository)  
**Returns**: <code>Promise.&lt;boolean&gt;</code> - A promise that resolves to true if the book is in the library, false otherwise.  

| Param | Type | Description |
| --- | --- | --- |
| bookId | <code>number</code> | The ID of the book to check. |

<a name="module_libraryRepository.getLibraryBookById"></a>

### libraryRepository.getLibraryBookById(id) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
Retrieves a library book by its ID from the database.

**Kind**: static method of [<code>libraryRepository</code>](#module_libraryRepository)  
**Returns**: <code>Promise.&lt;(Object\|null)&gt;</code> - A promise that resolves to the library book object if found, or null if not found.  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>number</code> | The ID of the library book to retrieve. |

<a name="module_libraryRepository.addBookToLibrary"></a>

### libraryRepository.addBookToLibrary(bookId, status) ⇒ <code>Promise.&lt;Object&gt;</code>
Adds a book to the library in the database.

**Kind**: static method of [<code>libraryRepository</code>](#module_libraryRepository)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - A promise that resolves to the added library book object.  

| Param | Type | Description |
| --- | --- | --- |
| bookId | <code>number</code> | The ID of the book to add to the library. |
| status | <code>string</code> | The status of the library book (e.g. 'want_to_read', 'reading', 'completed', 'dropped'). |

<a name="module_libraryRepository.putLibraryBook"></a>

### libraryRepository.putLibraryBook(id, updates) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
Completely updates a library book in the database.

**Kind**: static method of [<code>libraryRepository</code>](#module_libraryRepository)  
**Returns**: <code>Promise.&lt;(Object\|null)&gt;</code> - A promise that resolves to the updated library book object if found, or null if not found.  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>number</code> | The ID of the library book to update. |
| updates | <code>Object</code> | An object containing the properties to update. |

<a name="module_libraryRepository.patchLibraryBook"></a>

### libraryRepository.patchLibraryBook(id, updates) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
Partially updates a library book in the database.

**Kind**: static method of [<code>libraryRepository</code>](#module_libraryRepository)  
**Returns**: <code>Promise.&lt;(Object\|null)&gt;</code> - A promise that resolves to the updated library book object if found, or null if not found.  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>number</code> | The ID of the library book to update. |
| updates | <code>Object</code> | An object containing the properties to update. |

<a name="module_libraryRepository.removeBookFromLibrary"></a>

### libraryRepository.removeBookFromLibrary(id) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
Removes a book from the library in the database.

**Kind**: static method of [<code>libraryRepository</code>](#module_libraryRepository)  
**Returns**: <code>Promise.&lt;(Object\|null)&gt;</code> - A promise that resolves to the deleted library book object if found, or null if not found.  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>number</code> | The ID of the library book to remove. |

<a name="module_reviewRepository"></a>

## reviewRepository
This module provides functions to interact with the reviews table in the database.


* [reviewRepository](#module_reviewRepository)
    * [.getReviewByLibraryBookId(libraryBookId)](#module_reviewRepository.getReviewByLibraryBookId) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
    * [.getReviewById(id)](#module_reviewRepository.getReviewById) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
    * [.createReview(review)](#module_reviewRepository.createReview) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.updateReview(id, review)](#module_reviewRepository.updateReview) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
    * [.deleteReview(id)](#module_reviewRepository.deleteReview) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>

<a name="module_reviewRepository.getReviewByLibraryBookId"></a>

### reviewRepository.getReviewByLibraryBookId(libraryBookId) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
Retrieves a review by its library book ID from the database.

**Kind**: static method of [<code>reviewRepository</code>](#module_reviewRepository)  
**Returns**: <code>Promise.&lt;(Object\|null)&gt;</code> - A promise that resolves to the review object if found, or null if not found.  

| Param | Type | Description |
| --- | --- | --- |
| libraryBookId | <code>number</code> | The library book ID to retrieve the review for. |

<a name="module_reviewRepository.getReviewById"></a>

### reviewRepository.getReviewById(id) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
Retrieves a review by its ID from the database.

**Kind**: static method of [<code>reviewRepository</code>](#module_reviewRepository)  
**Returns**: <code>Promise.&lt;(Object\|null)&gt;</code> - A promise that resolves to the review object if found, or null if not found.  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>number</code> | The ID of the review to retrieve. |

<a name="module_reviewRepository.createReview"></a>

### reviewRepository.createReview(review) ⇒ <code>Promise.&lt;Object&gt;</code>
Creates a new review in the database.

**Kind**: static method of [<code>reviewRepository</code>](#module_reviewRepository)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - A promise that resolves to the created review object.  

| Param | Type | Description |
| --- | --- | --- |
| review | <code>Object</code> | The review object to create. |
| review.library_book_id | <code>number</code> | The library book ID the review is for. |
| review.rating | <code>number</code> | The rating of the book (0-5). |
| review.review_text | <code>string</code> | The text content of the review. |

<a name="module_reviewRepository.updateReview"></a>

### reviewRepository.updateReview(id, review) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
Updates an existing review in the database.

**Kind**: static method of [<code>reviewRepository</code>](#module_reviewRepository)  
**Returns**: <code>Promise.&lt;(Object\|null)&gt;</code> - A promise that resolves to the updated review object if found, or null if not found.  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>number</code> | The ID of the review to update. |
| review | <code>Object</code> | The review object with updated properties. |

<a name="module_reviewRepository.deleteReview"></a>

### reviewRepository.deleteReview(id) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
Deletes a review from the database.

**Kind**: static method of [<code>reviewRepository</code>](#module_reviewRepository)  
**Returns**: <code>Promise.&lt;(Object\|null)&gt;</code> - A promise that resolves to the deleted review object if found, or null if not found.  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>number</code> | The ID of the review to delete. |

<a name="module_bookRoutes"></a>

## bookRoutes
Routes for book-related operations.

<a name="module_routes"></a>

## routes
Central export point for all Booklyte routes.
Provides a convenient way to import all route handlers.

<a name="module_libraryRoutes"></a>

## libraryRoutes
Routes for library-related operations.

<a name="module_page"></a>

## page
Centralized route handler for all page related routes in the application.

<a name="module_reviewsRoutes"></a>

## reviewsRoutes
Routes for review-related operations.
Reviews are nested under library books with the following routes:
GET    /library/books/:id/review
POST   /library/books/:id/review
PATCH  /library/books/:id/review
DELETE /library/books/:id/review

This router should be mounted at /library/books in the main application.

<a name="module_server"></a>

## server
Server entry point for Booklyte
Initializes and starts the Express server

<a name="module_bookService"></a>

## bookService
This module provides service functions for managing books in the database.
It acts as an intermediary between the controllers and the book repository.


* [bookService](#module_bookService)
    * [.getAllBooks()](#module_bookService.getAllBooks) ⇒ <code>Promise.&lt;(Array\|Object)&gt;</code>
    * [.getBookById(id)](#module_bookService.getBookById) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
    * [.createBook(book)](#module_bookService.createBook) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.searchExternalBooks(query, [limit])](#module_bookService.searchExternalBooks) ⇒ <code>Promise.&lt;(Array.&lt;Object&gt;\|Object)&gt;</code>
    * [.importBookFromOpenLibrary(openLibraryId)](#module_bookService.importBookFromOpenLibrary) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.putBook(id, book)](#module_bookService.putBook) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
    * [.patchBook(id, book)](#module_bookService.patchBook) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
    * [.deleteBook(id)](#module_bookService.deleteBook) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>

<a name="module_bookService.getAllBooks"></a>

### bookService.getAllBooks() ⇒ <code>Promise.&lt;(Array\|Object)&gt;</code>
Retrieves all books from the database.

**Kind**: static method of [<code>bookService</code>](#module_bookService)  
**Returns**: <code>Promise.&lt;(Array\|Object)&gt;</code> - A promise that resolves to an array of book objects with authors or an error object if not found.  
<a name="module_bookService.getBookById"></a>

### bookService.getBookById(id) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
Retrieves a book by its ID from the database.

**Kind**: static method of [<code>bookService</code>](#module_bookService)  
**Returns**: <code>Promise.&lt;(Object\|null)&gt;</code> - A promise that resolves to the book object with authors if found, or null if not found.  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>number</code> | The ID of the book to retrieve. |

<a name="module_bookService.createBook"></a>

### bookService.createBook(book) ⇒ <code>Promise.&lt;Object&gt;</code>
Creates a new book, adds and associates authors in the database.

**Kind**: static method of [<code>bookService</code>](#module_bookService)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - A promise that resolves to the created book object with authors.  

| Param | Type | Description |
| --- | --- | --- |
| book | <code>Object</code> | The book object to create. |

<a name="module_bookService.searchExternalBooks"></a>

### bookService.searchExternalBooks(query, [limit]) ⇒ <code>Promise.&lt;(Array.&lt;Object&gt;\|Object)&gt;</code>
Search external books via Open Library.

**Kind**: static method of [<code>bookService</code>](#module_bookService)  
**Returns**: <code>Promise.&lt;(Array.&lt;Object&gt;\|Object)&gt;</code> - A promise that resolves to an array of normalized book objects or an error object if the search fails.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| query | <code>string</code> |  | The search query string. |
| [limit] | <code>number</code> | <code>20</code> | Maximum number of results to return. |

<a name="module_bookService.importBookFromOpenLibrary"></a>

### bookService.importBookFromOpenLibrary(openLibraryId) ⇒ <code>Promise.&lt;Object&gt;</code>
Import a book from Open Library by its work id

**Kind**: static method of [<code>bookService</code>](#module_bookService)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - A promise that resolves to the imported book object with authors.  

| Param | Type | Description |
| --- | --- | --- |
| openLibraryId | <code>string</code> | The Open Library work ID. |

<a name="module_bookService.putBook"></a>

### bookService.putBook(id, book) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
Completely updates an existing book in the database.

**Kind**: static method of [<code>bookService</code>](#module_bookService)  
**Returns**: <code>Promise.&lt;(Object\|null)&gt;</code> - A promise that resolves to the updated book object with authors if found, or null if not found.  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>number</code> | The ID of the book to update. |
| book | <code>Object</code> | The book object with updated properties. |

<a name="module_bookService.patchBook"></a>

### bookService.patchBook(id, book) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
Partially updates an existing book in the database.

**Kind**: static method of [<code>bookService</code>](#module_bookService)  
**Returns**: <code>Promise.&lt;(Object\|null)&gt;</code> - A promise that resolves to the updated book object with authors if found, or null if not found.  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>number</code> | The ID of the book to update. |
| book | <code>Object</code> | The book object with updated properties. |

<a name="module_bookService.deleteBook"></a>

### bookService.deleteBook(id) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
Deletes a book from the database and removes it from library if present.

**Kind**: static method of [<code>bookService</code>](#module_bookService)  
**Returns**: <code>Promise.&lt;(Object\|null)&gt;</code> - A promise that resolves to the deleted book object if found, or null if not found.  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>number</code> | The ID of the book to delete. |

<a name="module_libraryService"></a>

## libraryService
This module provides service functions for managing library books in the database.
It acts as an intermediary between the controllers and the library repository.


* [libraryService](#module_libraryService)
    * [.isBookInLibrary(bookId)](#module_libraryService.isBookInLibrary) ⇒ <code>Promise.&lt;(boolean\|Object)&gt;</code>
    * [.getAllLibraryBooks()](#module_libraryService.getAllLibraryBooks) ⇒ <code>Promise.&lt;(Array\|Object)&gt;</code>
    * [.getLibraryBookById(id)](#module_libraryService.getLibraryBookById) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
    * [.addBookToLibrary(bookId, status)](#module_libraryService.addBookToLibrary) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.updateLibraryBook(id, updates, allowPartial)](#module_libraryService.updateLibraryBook) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
    * [.removeBookFromLibrary(id)](#module_libraryService.removeBookFromLibrary) ⇒ <code>Promise.&lt;(void\|{success: boolean, message: string, error: string})&gt;</code>

<a name="module_libraryService.isBookInLibrary"></a>

### libraryService.isBookInLibrary(bookId) ⇒ <code>Promise.&lt;(boolean\|Object)&gt;</code>
Checks if a book is already in the library.

**Kind**: static method of [<code>libraryService</code>](#module_libraryService)  
**Returns**: <code>Promise.&lt;(boolean\|Object)&gt;</code> - A promise that resolves to true if the book is in the library, false otherwise, or an error object.  

| Param | Type | Description |
| --- | --- | --- |
| bookId | <code>number</code> | The ID of the book to check. |

<a name="module_libraryService.getAllLibraryBooks"></a>

### libraryService.getAllLibraryBooks() ⇒ <code>Promise.&lt;(Array\|Object)&gt;</code>
Retrieves all library books from the database.

**Kind**: static method of [<code>libraryService</code>](#module_libraryService)  
**Returns**: <code>Promise.&lt;(Array\|Object)&gt;</code> - A promise that resolves to an array of library book objects or an error object if not found.  
<a name="module_libraryService.getLibraryBookById"></a>

### libraryService.getLibraryBookById(id) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
Retrieves a library book by its ID from the database.

**Kind**: static method of [<code>libraryService</code>](#module_libraryService)  
**Returns**: <code>Promise.&lt;(Object\|null)&gt;</code> - A promise that resolves to the library book object if found, or null if not found.  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>number</code> | The ID of the library book to retrieve. |

<a name="module_libraryService.addBookToLibrary"></a>

### libraryService.addBookToLibrary(bookId, status) ⇒ <code>Promise.&lt;Object&gt;</code>
Adds a book to the library in the database.

**Kind**: static method of [<code>libraryService</code>](#module_libraryService)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - A promise that resolves to the added library book object.  

| Param | Type | Description |
| --- | --- | --- |
| bookId | <code>number</code> | The ID of the book to add to the library. |
| status | <code>string</code> | The status of the library book (e.g. 'want_to_read', 'reading', 'completed', 'dropped'). |

<a name="module_libraryService.updateLibraryBook"></a>

### libraryService.updateLibraryBook(id, updates, allowPartial) ⇒ <code>Promise.&lt;(Object\|null)&gt;</code>
Updates a library book completely or partially in the database.

**Kind**: static method of [<code>libraryService</code>](#module_libraryService)  
**Returns**: <code>Promise.&lt;(Object\|null)&gt;</code> - A promise that resolves to the updated library book object if found, or null if not found.  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>number</code> | The ID of the library book to update. |
| updates | <code>Object</code> | An object containing the properties to update. |
| allowPartial |  | A boolean indicating whether to allow partial updates (default: true). |

<a name="module_libraryService.removeBookFromLibrary"></a>

### libraryService.removeBookFromLibrary(id) ⇒ <code>Promise.&lt;(void\|{success: boolean, message: string, error: string})&gt;</code>
Removes a book from the library in the database.

**Kind**: static method of [<code>libraryService</code>](#module_libraryService)  
**Returns**: <code>Promise.&lt;(void\|{success: boolean, message: string, error: string})&gt;</code> - A promise that resolves when the book is removed from the library.  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>number</code> | The ID of the library book to remove. |

<a name="module_reviewService"></a>

## reviewService
This module provides service functions for managing reviews in the database.
It acts as an intermediary between the controllers and the review repository.


* [reviewService](#module_reviewService)
    * _static_
        * [.getReviewByLibraryBookId(libraryBookId)](#module_reviewService.getReviewByLibraryBookId) ⇒ <code>Promise.&lt;(Object\|null\|{success: boolean, message: string, error: string})&gt;</code>
        * [.createReview(review)](#module_reviewService.createReview) ⇒ <code>Promise.&lt;(Object\|{success: boolean, message: string, error: string})&gt;</code>
        * [.updateReview(id, review)](#module_reviewService.updateReview) ⇒ <code>Promise.&lt;(Object\|null\|{success: boolean, message: string, error: string})&gt;</code>
        * [.deleteReview(id)](#module_reviewService.deleteReview) ⇒ <code>Promise.&lt;(Object\|null\|{success: boolean, message: string, error: string})&gt;</code>
    * _inner_
        * [~validateReview(review, isUpdate)](#module_reviewService..validateReview) ⇒ <code>Object</code>

<a name="module_reviewService.getReviewByLibraryBookId"></a>

### reviewService.getReviewByLibraryBookId(libraryBookId) ⇒ <code>Promise.&lt;(Object\|null\|{success: boolean, message: string, error: string})&gt;</code>
Retrieves a review by its library book ID from the database.

**Kind**: static method of [<code>reviewService</code>](#module_reviewService)  
**Returns**: <code>Promise.&lt;(Object\|null\|{success: boolean, message: string, error: string})&gt;</code> - A promise that resolves to the review object if found, null if not found, or an error object.  

| Param | Type | Description |
| --- | --- | --- |
| libraryBookId | <code>number</code> | The library book ID to retrieve the review for. |

<a name="module_reviewService.createReview"></a>

### reviewService.createReview(review) ⇒ <code>Promise.&lt;(Object\|{success: boolean, message: string, error: string})&gt;</code>
Creates a new review in the database with constraint validation.
Incorporates error codes for foreign key violations, unique violations, and check constraint violations.

**Kind**: static method of [<code>reviewService</code>](#module_reviewService)  
**Returns**: <code>Promise.&lt;(Object\|{success: boolean, message: string, error: string})&gt;</code> - A promise that resolves to the created review object or an error object.  

| Param | Type | Description |
| --- | --- | --- |
| review | <code>Object</code> | The review object to create. |
| review.library_book_id | <code>number</code> | The library book ID the review is for. |
| review.rating | <code>number</code> | The rating of the book (0-5). |
| review.review_text | <code>string</code> | The text content of the review. |

<a name="module_reviewService.updateReview"></a>

### reviewService.updateReview(id, review) ⇒ <code>Promise.&lt;(Object\|null\|{success: boolean, message: string, error: string})&gt;</code>
Updates an existing review in the database with constraint validation.
Incorporates error codes for check constraint violations.

**Kind**: static method of [<code>reviewService</code>](#module_reviewService)  
**Returns**: <code>Promise.&lt;(Object\|null\|{success: boolean, message: string, error: string})&gt;</code> - A promise that resolves to the updated review object if found, null if not found, or an error object.  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>number</code> | The ID of the review to update. |
| review | <code>Object</code> | The review object with updated properties. |
| [review.rating] | <code>number</code> | The updated rating of the book (0-5). |
| [review.review_text] | <code>string</code> | The updated text content of the review. |

<a name="module_reviewService.deleteReview"></a>

### reviewService.deleteReview(id) ⇒ <code>Promise.&lt;(Object\|null\|{success: boolean, message: string, error: string})&gt;</code>
Deletes a review from the database.

**Kind**: static method of [<code>reviewService</code>](#module_reviewService)  
**Returns**: <code>Promise.&lt;(Object\|null\|{success: boolean, message: string, error: string})&gt;</code> - A promise that resolves to the deleted review object if found, null if not found, or an error object.  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>number</code> | The ID of the review to delete. |

<a name="module_reviewService..validateReview"></a>

### reviewService~validateReview(review, isUpdate) ⇒ <code>Object</code>
Validates review data against database constraints.

**Kind**: inner method of [<code>reviewService</code>](#module_reviewService)  
**Returns**: <code>Object</code> - Validation result.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| review | <code>Object</code> |  | The review object to validate. |
| isUpdate | <code>boolean</code> | <code>false</code> | Whether this is an update operation (library_book_id not required). |

<a name="module_errorHandler"></a>

## errorHandler
Handles service errors in a centralized manner.


* [errorHandler](#module_errorHandler)
    * [.handleServiceError(error, message)](#module_errorHandler.handleServiceError) ⇒ <code>Object</code>
    * [.handleControllerError(err, message, req, next)](#module_errorHandler.handleControllerError)

<a name="module_errorHandler.handleServiceError"></a>

### errorHandler.handleServiceError(error, message) ⇒ <code>Object</code>
Centralized service error handling.

**Kind**: static method of [<code>errorHandler</code>](#module_errorHandler)  

| Param | Type | Description |
| --- | --- | --- |
| error | <code>Error</code> \| <code>unknown</code> | The thrown error. |
| message | <code>string</code> | User-facing message describing the failed operation. |

<a name="module_errorHandler.handleControllerError"></a>

### errorHandler.handleControllerError(err, message, req, next)
Centralized controller error handling middleware for Express.

**Kind**: static method of [<code>errorHandler</code>](#module_errorHandler)  

| Param | Type | Description |
| --- | --- | --- |
| err | <code>Error</code> | The error object. |
| message | <code>string</code> \| <code>null</code> | User-facing message describing the failed operation. |
| req | <code>Object</code> | The Express request object. |
| next | <code>function</code> | The next middleware function. |

<a name="module_validationHandler"></a>

## validationHandler
This file contains utility functions that can be used throughout the application.


* [validationHandler](#module_validationHandler)
    * [.destructureAndValidate(obj, [allowPartial])](#module_validationHandler.destructureAndValidate) ⇒ <code>Object</code>
    * [.validateId(id, errorObject, errorMessage)](#module_validationHandler.validateId) ⇒ <code>Object</code>
    * [.normalizeId(keyOrId)](#module_validationHandler.normalizeId) ⇒ <code>string</code> \| <code>null</code>
    * [.extractStringValue(value)](#module_validationHandler.extractStringValue) ⇒ <code>string</code> \| <code>null</code>
    * [.strictJsonParse(value, fallback)](#module_validationHandler.strictJsonParse) ⇒ <code>Object</code> \| <code>Array</code> \| <code>null</code>
    * [.executeTransaction(client, operation)](#module_validationHandler.executeTransaction) ⇒ <code>Promise.&lt;T&gt;</code>

<a name="module_validationHandler.destructureAndValidate"></a>

### validationHandler.destructureAndValidate(obj, [allowPartial]) ⇒ <code>Object</code>
Helper for destructuring object into key-value pairs and validating required fields.
/**
Destructures an object into its keys and values, and validates that all required fields are present.

**Kind**: static method of [<code>validationHandler</code>](#module_validationHandler)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| obj |  |  | The object to destructure and validate. |
| [allowPartial] | <code>boolean</code> | <code>false</code> | Whether to allow partial updates (missing fields are okay). |

<a name="module_validationHandler.validateId"></a>

### validationHandler.validateId(id, errorObject, errorMessage) ⇒ <code>Object</code>
Validates that the provided ID is a number and not null or undefined.

**Kind**: static method of [<code>validationHandler</code>](#module_validationHandler)  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>number</code> \| <code>string</code> | The ID to validate (can be string from route params). |
| errorObject | <code>Error</code> \| <code>unknown</code> | The error object to pass to the error handler if validation fails. |
| errorMessage | <code>string</code> | The error message to pass to the error handler if validation fails. |

<a name="module_validationHandler.normalizeId"></a>

### validationHandler.normalizeId(keyOrId) ⇒ <code>string</code> \| <code>null</code>
Extracts and normalizes an ID from a key or URL path.
Uses regex to extract the last segment before any trailing slash.

**Kind**: static method of [<code>validationHandler</code>](#module_validationHandler)  
**Returns**: <code>string</code> \| <code>null</code> - The normalized ID, or null if invalid.  

| Param | Type | Description |
| --- | --- | --- |
| keyOrId | <code>string</code> \| <code>number</code> \| <code>null</code> \| <code>undefined</code> | The key or ID to normalize. |

**Example**  
```js
normalizeId("/works/OL123W") // Returns "OL123W"
normalizeId("OL123W") // Returns "OL123W"
normalizeId("/authors/OL456A/") // Returns "OL456A"
normalizeId(null) // Returns null
```
<a name="module_validationHandler.extractStringValue"></a>

### validationHandler.extractStringValue(value) ⇒ <code>string</code> \| <code>null</code>
Safely extracts a value from an object that may be a string or nested object.
Commonly used for API responses where descriptions can be either format.

**Kind**: static method of [<code>validationHandler</code>](#module_validationHandler)  
**Returns**: <code>string</code> \| <code>null</code> - The extracted string value, or null if invalid.  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> \| <code>Object</code> \| <code>null</code> \| <code>undefined</code> | The value to extract. |

**Example**  
```js
extractStringValue("plain text") // Returns "plain text"
extractStringValue({ value: "nested text" }) // Returns "nested text"
extractStringValue(null) // Returns null
```
<a name="module_validationHandler.strictJsonParse"></a>

### validationHandler.strictJsonParse(value, fallback) ⇒ <code>Object</code> \| <code>Array</code> \| <code>null</code>
Strictly parses a JSON string.

**Kind**: static method of [<code>validationHandler</code>](#module_validationHandler)  
**Returns**: <code>Object</code> \| <code>Array</code> \| <code>null</code> - The parsed JSON, or the fallback if invalid.  
**Throws**:

- <code>Error</code> If parsing fails and no fallback is provided.


| Param | Type | Description |
| --- | --- | --- |
| value | <code>any</code> | The value to parse. |
| fallback | <code>any</code> | What to return if parsing fails. |

**Example**  
```js
strictJsonParse('{"key": "value"}') // Returns { key: "value" }
strictJsonParse('invalid json', {}) // Returns {}
strictJsonParse('invalid json') // Throws Error
```
<a name="module_validationHandler.executeTransaction"></a>

### validationHandler.executeTransaction(client, operation) ⇒ <code>Promise.&lt;T&gt;</code>
Executes a database operation within a transaction with automatic rollback on error.

**Kind**: static method of [<code>validationHandler</code>](#module_validationHandler)  
**Returns**: <code>Promise.&lt;T&gt;</code> - The result of the operation.  
**Throws**:

- <code>Error</code> If the operation fails, transaction is rolled back.


| Param | Type | Description |
| --- | --- | --- |
| client | <code>Object</code> | The database client. |
| operation | <code>function</code> | The async operation to execute within the transaction. |

**Example**  
```js
const result = await executeTransaction(client, async () => {
  await client.query("INSERT INTO books ...");
  return await client.query("SELECT * FROM books");
});
```
<a name="formatPublishedDate"></a>

## formatPublishedDate(dateString) ⇒ <code>string</code>
Format published date to be human-readable
Handles various date formats and formats them appropriately

**Kind**: global function  
**Returns**: <code>string</code> - Formatted date string  

| Param | Type | Description |
| --- | --- | --- |
| dateString | <code>string</code> | The date string to format |

<a name="initFlashMessages"></a>

## initFlashMessages()
Flash message dismissal functionality
Handles the dismissal of flash messages when the dismiss button is clicked

**Kind**: global function  
<a name="initFormValidation"></a>

## initFormValidation()
Form validation module
Provides client-side form validation for HTMX forms

**Kind**: global function  
<a name="initHtmxFeedback"></a>

## initHtmxFeedback()
Makes failed HTMX requests visible in the shared flash-message region.

**Kind**: global function  
<a name="initHtmxRedirect"></a>

## initHtmxRedirect()
HTMX redirect functionality
Handles redirect after successful HTMX requests for forms with redirect-on-success class

**Kind**: global function  
<a name="initImageFallback"></a>

## initImageFallback()
Image fallback functionality
Handles fallback images for book covers when the original image fails to load

**Kind**: global function  
<a name="initLibrarySearch"></a>

## initLibrarySearch()
Filters the rendered library list without a network request.

**Kind**: global function  
<a name="initMobileNavigation"></a>

## initMobileNavigation()
Mobile navigation toggle functionality
Handles the mobile navigation menu toggle, close on outside click, and close on link click

**Kind**: global function  
<a name="initThemeToggle"></a>

## initThemeToggle()
Theme toggle module
Handles switching between light and dark modes

**Kind**: global function  
