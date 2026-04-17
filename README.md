# HNG Stage 1B – Profile Card

This project is a **responsive and accessible Profile Card** built with **semantic HTML, modern CSS, and vanilla JavaScript**.
It was developed as part of the **Stage 1B task** for the HNG Internship.

The card displays basic user information including name, biography, avatar image, social links, hobbies, dislikes, and the current epoch time in milliseconds.

---

##  Live Demo

Add your deployed link here:

```
https://hng-stage0-todo-card-three.vercel.app/
```

---

##  Repository

```
https://github.com/Dokiiworld/hng-stage1b-profile-card
```

---

## Features

* Responsive profile card layout
* Semantic HTML structure for accessibility
* Dynamic display of current epoch time in milliseconds
* Accessible avatar image with descriptive alt text
* Social media links that open in a new tab
* Hobbies and dislikes displayed as structured lists
* Keyboard-navigable interactive elements
* Fully testable UI using `data-testid` attributes

---

## Technologies Used

* HTML5 (Semantic Markup)
* CSS3 (Flexbox & Responsive Design)
* Vanilla JavaScript

---

## Testable Elements

All required elements include `data-testid` attributes for automated testing.

Examples:

* `test-profile-card`
* `test-user-name`
* `test-user-bio`
* `test-user-avatar`
* `test-user-time`
* `test-user-social-links`
* `test-user-hobbies`
* `test-user-dislikes`

---

## Time Implementation

The current time is generated using:

```
Date.now()
```

This returns the **current epoch time in milliseconds**.
The value is displayed in the UI and updated periodically.

---

## Accessibility

The project follows basic accessibility best practices:

* Semantic HTML elements (`article`, `header`, `figure`, `nav`, `section`)
* Meaningful `alt` text for images
* Keyboard-accessible social links
* Visible focus states for interactive elements
* `aria-live="polite"` used for time updates so screen readers can detect changes

---

## Responsiveness

The layout adapts across screen sizes:

**Mobile**

* Avatar
* Name
* Bio
* Other content stacked vertically

**Tablet/Desktop**

* Avatar positioned to the left
* Name and bio displayed on the right

Flexbox and media queries ensure the layout remains stable with varying content lengths.

---

##  How to Run Locally

Clone the repository:

```
git clone https://github.com/Dokiiworld/hng-stage1b-profile-card
```

Navigate into the project folder:

```
cd hng-stage1b-profile-card
```

Open `index.html` in your browser.

---

## 👨‍💻 Author

**Olakunle Matthew Idepefo**

GitHub:
https://github.com/Dokiiworld
