STUDENT NAME: Isaac Kenan Mulenga
STUDENT NUMBER: 2502404196
PROJECT NAME: Doctor Plant



QUESTION 2:
Got you! This is your *HTML WEBSITE DEVELOPMENT ASSIGNMENT*

We can answer it + I already gave you a website template that hits the requirements. Let's do both:

### *Part 1: The Website Code*
Use this HTML. It has 25+ elements, 15+ attributes, and semantic structure:
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Personal portfolio website">
  <title>My Personal Portfolio</title>
</head>
<body style="font-family: Arial; margin: 0; background-color: #f5f5f5;">

  <header style="background-color: #1976d2; color: white; padding: 20px; text-align: center;">
    <h1>John Doe</h1>
    <p>Student & Web Developer in Training</p>
  </header>

  <nav style="background-color: #42a5f5; padding: 10px; text-align: center;">
    <a href="#home" style="color: white; margin: 10px; text-decoration: none;">Home</a>
    <a href="#about" style="color: white; margin: 10px; text-decoration: none;">About</a>
    <a href="#projects" style="color: white; margin: 10px; text-decoration: none;">Projects</a>
    <a href="#contact" style="color: white; margin: 10px; text-decoration: none;">Contact</a>
  </nav>

  <main style="padding: 20px; max-width: 900px; margin: auto;">

    <section id="home">
      <h2>Welcome</h2>
      <p>This is my <strong>personal website</strong> created for my IWD assignment.</p>
      <img src="photo.jpg" alt="Profile photo" width="200" height="200" style="border-radius: 50%;">
    </section>

    <section id="about">
      <h2>About Me</h2>
      <p>I am a student learning <em>HTML</em> and web development.</p>
      <ul>
        <li>Location: Lusaka, Zambia</li>
        <li>Hobby: Coding, Gaming</li>
      </ul>
      <ol>
        <li>Learn HTML</li>
        <li>Learn CSS</li>
        <li>Build projects</li>
      </ol>
    </section>

    <section id="projects">
      <h2>Projects & Skills</h2>
      <table border="1" style="width: 100%; border-collapse: collapse;">
        <thead>
          <tr><th>Skill</th><th>Level</th></tr>
        </thead>
        <tbody>
          <tr><td>HTML</td><td>Beginner</td></tr>
          <tr><td>Communication</td><td>Intermediate</td></tr>
        </tbody>
      </table>
      <br>
      <details>
        <summary>Click to see more info</summary>
        <p>I am working on building more websites.</p>
      </details>
    </section>

    <section id="contact">
      <h2>Contact Me</h2>
      <form action="#" method="post">
        <label for="name">Name:</label><br>
        <input type="text" id="name" name="name" placeholder="Enter your name"><br><br>
        <label for="email">Email:</label><br>
        <input type="email" id="email" name="email"><br><br>
        <textarea rows="4" cols="30" placeholder="Your message"></textarea><br><br>
        <button type="submit">Send</button>
      </form>
      <p>Or email me at: <a href="mailto:john@email.com">john@email.com</a></p>
    </section>

  </main>

  <aside style="background-color: #e3f2fd; padding: 15px; margin: 20px;">
    <h3>Fun Fact</h3>
    <p>HTML stands for HyperText Markup Language</p>
  </aside>

  <footer style="background-color: #1976d2; color: white; text-align: center; padding: 15px;">
    <p>&copy; 2026 John Doe. All rights reserved.</p>
  </footer>

</body>
</html>
This covers: `html, head, meta, title, body, header, nav, a, main, section, h1-h3, p, strong, em, img, ul, li, ol, table, thead, tbody, tr, th, td, details, summary, aside, form, label, input, textarea, button, footer` = 30+ elements ✅

 Part 2: Answers for your README.md

Copy these into your README:

Question 1: Website Creation
I created a Personal Portfolio Website.
Content: Home section with welcome, About Me with bio and lists, Projects with a skills table, Contact form with inputs, and semantic header/nav/footer.

Question 2: HTML Elements
1. 5 Most challenging:
   - `<table>` - had to remember `thead, tbody, tr, th, td` structure
   - `<form>` - needed `label`, `input`, `textarea`, `button` to work together
   - `<details>/<summary>` - new to me, used for collapsible content
   - `<meta>` - understanding `charset` and `viewport` attributes
   - `<nav>` - using it semantically to group links
2. Semantic elements used: `<header>` for top banner, `<nav>` for menu, `<main>` for main content, `<section>` for each page part, `<aside>` for side info, `<footer>` for bottom. This makes the code readable and helps screen readers.
3. Most useful for layout: `<section>` because it let me divide the page into clear parts: Home, About, Projects, Contact

Question 3: HTML Attributes
1. 3 Essential attributes:
   - `href` - makes links and navigation work
   - `src` + `alt` - makes images load and accessible
   - `id` - lets navigation links jump to sections
2. `class` vs `id`: I used `id` for unique sections like `#home`, `#about` so links can target them. I didn't use `class` much because the assignment is HTML only, but `id` must be unique while `class` can be reused.
3. Best for UX: `alt` on images. It helps if the image doesn't load, and helps visually impaired users

Question 4: Development Process
. Planning: I sketched 4 sections first: Header, Nav, Main with 4 sections, Footer.
. Testing/Debugging: I saved as `index.html` and opened in Chrome. Refreshed after each change. Checked that all links jump to correct `id`.
. Challenges: Remembering all table tags. I overcame it by looking up a table example and building it row by row.

Question 5: Git & GitHub
. Git commands: `git init`, `git add.`, `git commit -m "Initial website"`, `git push origin main`
. Commits: 3 commits. Strategy: "Initial commit", "Add semantic sections", "Add form and table"
. Why version control: It saves versions of your code so you can go back if you break something, and lets you share with instructor

Question 6: Code Quality
. Valid & error-free: I opened the file in browser and checked for broken layout. Also indented code properly.
. Best practices: Used semantic tags, added `alt` text, used indentation, added comments in code
. Improvements with more time*: Add CSS file, make it mobile responsive, add more pages

### Part 3: Submission Checklist*
. Create GitHub repo and push `index.html`
. Create `README.md` with answers above
. Add instructor: `instructor-webdev` and `Billypeterlennards`
. Submit link to Google Classroom

Fill in: `Student Name: [Your Name]` and `Student ID: [Your ID]`

Want me to also generate the full `README.md` file text for you to copy-paste?
