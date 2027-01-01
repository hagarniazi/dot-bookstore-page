# Dot Bookstore – Website Overhaul Proposal

## 1. Website Overview and Current Problems

Dot Bookstore needs a website overhaul to improve the customer experience and make the website easier to maintain.

The current website has several limitations:

- The book catalogue is outdated and requires manual updates.
- The website does not provide a search feature.
- Customers cannot purchase books online.
- There is no Notify Me feature for unavailable books.
- The website needs a better mobile-friendly experience.

## 2. Lighthouse Audit Results

The website was tested using Google Lighthouse in Chrome Incognito mode with the Mobile setting enabled.

| Category       | Score |
| -------------- | ----: |
| Performance    |   100 |
| Accessibility  |   100 |
| Best Practices |    96 |
| SEO            |    90 |

The audit showed strong results in performance and accessibility. Best Practices and SEO still have room for improvement.

The Lighthouse report screenshot is saved in `images/lighthouse-before.png`.

## 3. Project Goals

The project has three measurable goals:

1. Make all website pages responsive on mobile, tablet, and desktop, and achieve Lighthouse scores of at least 95 in Performance, 100 in Accessibility, 95 in Best Practices, and 95 in SEO.
2. Allow customers to search the book catalogue and find books easily.
3. Implement a Notify Me form that saves customer information and supports notifications when unavailable books become available.

## 4. Proposed Pages and Features

- **Home Page:** Introduce the bookstore and display featured books.
- **About Page:** Provide information about the bookstore.
- **Book Catalogue:** Display books with search and filtering options.
- **Book Details Page:** Show book information, descriptions, and availability.
- **Notify Me Form:** Allow customers to submit their details to receive availability notifications.

## 5. Recommended Tools and Technologies

- HTML5 for website structure.
- CSS3 and Bootstrap for styling and responsive design.
- JavaScript for interactive features.
- Node.js and Express.js for backend functionality.
- A database to store book information and customer requests.
- Git and GitHub for version control and collaboration.
- Google Lighthouse for performance and quality testing.

## 6. Development Phases

1. **Planning and Design:** Define requirements and prepare the responsive website structure.
2. **Frontend Development:** Build the Home and About pages and create the responsive layout.
3. **Catalogue Development:** Build the book catalogue and connect it to an API and database.
4. **Notify Me Development:** Create the form and connect it to the backend to save customer requests.
5. **Testing and Deployment:** Test all features, fix issues, run Lighthouse audits, and deploy the website.

## 7. Git and GitHub Workflow

The team will use Git for version control and GitHub for collaboration.

- Create a separate branch for each feature or task.
- Commit changes regularly with clear messages.
- Push branches to GitHub.
- Open Pull Requests for code review.
- Review changes and fix any issues before merging into the main branch.

## 8. Project Risks

| Risk                   | Proposed Solution                                    |
| ---------------------- | ---------------------------------------------------- |
| Website loading slowly | Optimize images and reduce unnecessary files.        |
| Database or API errors | Test API requests and handle errors properly.        |
| Security issues        | Use HTTPS and validate user input.                   |
| Development delays     | Divide tasks into smaller stages and track progress. |

---

# Part A – Written Answers

## 1. Static Website vs. Full-Stack Application

A static website is suitable for simple pages that display fixed information, while a full-stack web application is better for features that need dynamic data and user interaction. The About page can be static because its content does not change frequently. The book catalogue should be part of a full-stack application because customers need to search and view updated book information from a database. The Notify Me form also needs a back end and database to save customer details and send notifications when books become available again.

## 2. Three Important Website Issues

The first problem is poor performance because the large 2.4 MB hero image causes the page to load slowly, especially for mobile users. I would compress the image and use modern formats like WebP.

The second problem is poor accessibility because light grey text is difficult to read and book covers have no alternative text. This affects users with visual impairments, so I would improve text contrast and add descriptive alt attributes to images.

The third problem is the lack of HTTPS because the original website loads over HTTP. This affects all visitors by reducing connection security and trust. I would enable HTTPS to protect users and ensure secure browsing.

## 3. Development Stages and Git Workflow

First, the team should build the responsive website structure and the static pages, including the About page, because they provide the foundation for the entire website.

Second, the team should build the book catalogue with search functionality, connected to an API and database, so customers can find updated books.

Third, the team should develop the Notify Me form, connect it to the database, and test the complete website to ensure everything works correctly.

The team should use Git branches so each developer can work independently. They should create pull requests for their changes, review each other's code, fix any issues, and merge approved changes into the main branch.
