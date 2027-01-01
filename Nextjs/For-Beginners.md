

# Next.js Guide for Beginners

## 1. What is Next.js?

Next.js is a React framework used to build modern web applications.

It provides features such as:

- File-based routing
- Server-side rendering (SSR)
- Static site generation (SSG)
- API routes
- Image optimization
- SEO-friendly pages
- Server Components

**Why use Next.js?**

Next.js makes it easier to build fast, scalable, and SEO-friendly websites without configuring everything manually.

## 2. What Should You Know First?

Before learning Next.js, you should understand:

- Basic HTML
- CSS
- JavaScript (ES6+)
- Basic React
- Components and Props
- React Hooks

You don't need to be an expert in React to get started.

## 3. Install Node.js

Next.js requires Node.js.

Download it from:

https://nodejs.org/

Check your installation:

```bash
node -v
npm -v
```

## 4. Create Your First Next.js Project

Open your terminal and run:

```bash
npx create-next-app@latest my-next-app
```

Follow the setup instructions.

Navigate into your project:

```bash
cd my-next-app
```

Start the development server:

```bash
npm run dev
```

Open your browser:

http://localhost:3000

Congratulations! Your Next.js application is running.

## 5. Understand the Project Structure

A basic Next.js project looks like this:

```text
my-next-app/
├── app/
│   ├── favicon.ico
│   ├── globals.css
│   ├── layout.js
│   └── page.js
├── public/
├── node_modules/
├── package.json
└── next.config.js
```

### Important Files

| File | Purpose |
|---|---|
| `app/` | Application routes |
| `page.js` | Homepage |
| `layout.js` | Shared page layout |
| `globals.css` | Global styles |
| `public/` | Static files and images |
| `package.json` | Project dependencies and scripts |
| `next.config.js` | Next.js configuration |

## 6. Create Your First Page

Open `app/page.js`.

```jsx
export default function Home() {
  return (
    <main>
      <h1>Welcome to Next.js!</h1>
      <p>This is my first Next.js application.</p>
    </main>
  );
}
```

Every file named `page.js` inside the App Router defines a route.

## 7. Learn File-Based Routing

Next.js uses folders to create routes automatically.

Example:

```text
app/
├── page.js
├── about/
│   └── page.js
└── contact/
    └── page.js
```

Your website will have these routes:

- `/` → Homepage
- `/about` → About page
- `/contact` → Contact page

You don't need to install a separate routing library.

## 8. Create Components

Components help you reuse code.

Create a folder called `components`.

**components/Navbar.js**

```jsx
export default function Navbar() {
  return (
    <nav>
      <h2>My Website</h2>

      <ul>
        <li>Home</li>
        <li>About</li>
        <li>Contact</li>
      </ul>
    </nav>
  );
}
```

Use the component inside `app/page.js`:

```jsx
import Navbar from "@/components/Navbar";

export default function Home() {
  return (
    <main>
      <Navbar />
      <h1>Hello, Next.js!</h1>
    </main>
  );
}
```

## 9. Understand Layouts

Layouts allow you to share UI between multiple pages.

Open `app/layout.js`:

```jsx
export const metadata = {
  title: "My Next.js Website",
  description: "My first Next.js project",
};

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        {children}
      </body>
    </html>
  );
}
```

The `children` property represents the current page content.

## 10. Add CSS

Open `app/globals.css`:

```css
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f5f5f5;
}

main {
  padding: 30px;
}

h1 {
  color: #222;
}
```

Import the global stylesheet inside `app/layout.js`:

```jsx
import "./globals.css";
```

## 11. Client Components

Next.js uses Server Components by default in the App Router.

Use Client Components when you need:

- React state
- Event handlers
- Browser APIs
- Interactive UI
- Effects and other client-side hooks

Example:

```jsx
"use client";

import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h2>Count: {count}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>
    </div>
  );
}
```

The `"use client"` directive must appear at the top of the file.

## 12. Navigate Between Pages

Use the built-in `Link` component.

```jsx
import Link from "next/link";

export default function Navbar() {
  return (
    <nav>
      <Link href="/">Home</Link>
      <Link href="/about">About</Link>
      <Link href="/contact">Contact</Link>
    </nav>
  );
}
```

Using `Link` provides client-side navigation.

## 13. Display Images

Next.js provides an optimized Image component.

```jsx
import Image from "next/image";

export default function Home() {
  return (
    <Image
      src="/profile.png"
      alt="Profile image"
      width={300}
      height={300}
    />
  );
}
```

Place your image inside the `public` folder.

## 14. Fetch Data

You can fetch data directly inside an async Server Component.

```jsx
export default async function UsersPage() {
  const response = await fetch(
    "https://jsonplaceholder.typicode.com/users"
  );

  const users = await response.json();

  return (
    <main>
      <h1>Users</h1>

      {users.map((user) => (
        <p key={user.id}>{user.name}</p>
      ))}
    </main>
  );
}
```

Server Components are useful for fetching data without sending the fetching logic to the browser.

## 15. API Routes

You can create backend API endpoints using Route Handlers.

Create:

`app/api/hello/route.js`

```jsx
export async function GET() {
  return Response.json({
    message: "Hello from Next.js API!",
  });
}
```

Visit:

```text
http://localhost:3000/api/hello
```

You will receive a JSON response.

## 16. Build Your Application

When your application is ready, create a production build:

```bash
npm run build
```

Start the production server:

```bash
npm start
```

## 17. Deploy Your Website

You can deploy a Next.js application using Vercel.

Basic steps:

1. Create a GitHub repository.
2. Push your Next.js project to GitHub.
3. Visit https://vercel.com/
4. Import your GitHub repository.
5. Configure your project.
6. Deploy your website.

Your website will receive a public URL.

---

# What Should You Learn Next?

Here is a suggested learning roadmap:

1. React fundamentals
2. Next.js App Router
3. Components and layouts
4. Dynamic routes
5. Server and Client Components
6. Data fetching
7. API Route Handlers
8. Database integration
9. Authentication
10. Deployment

## Beginner Practice Projects

Try building these projects to improve your skills:

- Personal Portfolio Website
- Simple Blog Website
- Todo Application
- Weather Application
- Product Listing Website
- Basic Dashboard

## Final Tips

- Practice coding every day.
- Read the official documentation.
- Build small projects before large applications.
- Understand Server and Client Components.
- Learn React fundamentals alongside Next.js.

**Official Documentation:** https://nextjs.org/docs

Happy Coding!
