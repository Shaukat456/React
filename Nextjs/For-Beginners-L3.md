---
title: "Next.js Routing Guide for Beginners"
description: "Learn Next.js App Router, file-based routing, dynamic routes, nested layouts, navigation, route groups, loading states, and more."
---

# Next.js Routing Guide

## 1. What is Routing?

Routing is the process of deciding which page to display when a user visits a particular URL.

For example:

- `example.com/` → Home page
- `example.com/about` → About page
- `example.com/contact` → Contact page
- `example.com/products` → Products page

In simple words, routing connects URLs to pages in your application.

### Real-World Analogy

Imagine a shopping mall.

The mall has different sections:

- Food court
- Clothing store
- Electronics store
- Bookstore

When you visit a particular section, you see the products available there.

A website works similarly.

Each URL represents a different destination, and routing takes visitors to the correct page.

## 2. What is App Router?

Next.js provides two routing systems:

1. App Router
2. Pages Router

**App Router** is the modern routing system introduced in Next.js 13.

It uses the `app` directory and supports:

- Nested layouts
- Server Components
- Client Components
- Loading UI
- Error handling
- Dynamic routes
- Streaming

We will focus on App Router throughout this guide.

## 3. File-Based Routing

Next.js uses folders and files to define routes.

You don't need to manually configure every route.

### Example Folder Structure

```text
app/
├── page.js
├── about/
│   └── page.js
├── contact/
│   └── page.js
└── services/
    └── page.js
```

### How It Works

| File | URL |
|---|---|
| `app/page.js` | `/` |
| `app/about/page.js` | `/about` |
| `app/contact/page.js` | `/contact` |
| `app/services/page.js` | `/services` |

**Important:** A folder alone does not create a publicly accessible page. A `page.js` or `page.tsx` file defines the route.

### Create Your Homepage

`app/page.js`

```jsx
export default function HomePage() {
  return (
    <main>
      <h1>Welcome Home!</h1>
      <p>This is the homepage.</p>
    </main>
  );
}
```

### Create an About Page

`app/about/page.js`

```jsx
export default function AboutPage() {
  return (
    <main>
      <h1>About Us</h1>
      <p>Learn more about our company.</p>
    </main>
  );
}
```

Now visit:

- `localhost:3000`
- `localhost:3000/about`

Next.js automatically handles the routing.

---

## 4. Nested Routes

Nested routes are routes inside other routes.

### Real-World Analogy

Imagine a university:

- University
  - Computer Science Department
    - Web Development
    - Artificial Intelligence

Each section has its own location inside the university.

Websites work similarly.

### Folder Structure

```text
app/
├── dashboard/
│   ├── page.js
│   ├── profile/
│   │   └── page.js
│   └── settings/
│       └── page.js
```

### Resulting URLs

| File | URL |
|---|---|
| `dashboard/page.js` | `/dashboard` |
| `dashboard/profile/page.js` | `/dashboard/profile` |
| `dashboard/settings/page.js` | `/dashboard/settings` |

### Example

`app/dashboard/profile/page.js`

```jsx
export default function ProfilePage() {
  return (
    <h1>User Profile</h1>
  );
}
```

Visit:

`localhost:3000/dashboard/profile`

---

## 5. Dynamic Routes

Sometimes you don't know every URL in advance.

For example, an e-commerce website may have thousands of products.

You don't want to create a separate folder for every product.

Instead, use dynamic routes.

### Real-World Analogy

Imagine a hotel with hundreds of rooms.

Every room has a different room number:

- Room 101
- Room 102
- Room 103

The room structure is the same, but the room number changes.

Dynamic routes work similarly.

### Folder Structure

```text
app/
└── products/
    └── [id]/
        └── page.js
```

The `[id]` folder represents a dynamic route segment.

### Example

`app/products/[id]/page.js`

```jsx
export default async function ProductPage({ params }) {
  const { id } = await params;

  return (
    <main>
      <h1>Product Details</h1>
      <p>Product ID: {id}</p>
    </main>
  );
}
```

Now these URLs work:

- `/products/101`
- `/products/102`
- `/products/103`

Each URL uses the same page component but receives a different ID.

**Note:** In modern App Router versions, `params` is asynchronous and should be awaited.

### Real-World Use Cases

- Product details
- Blog articles
- User profiles
- Categories
- Job listings
- Course details

---

## 6. Multiple Dynamic Route Segments

You can use multiple dynamic segments in one URL.

### Folder Structure

```text
app/
└── shop/
    └── [category]/
        └── [productId]/
            └── page.js
```

### Example

`app/shop/[category]/[productId]/page.js`

```jsx
export default async function ProductPage({ params }) {
  const { category, productId } = await params;

  return (
    <main>
      <h1>Product Details</h1>
      <p>Category: {category}</p>
      <p>Product ID: {productId}</p>
    </main>
  );
}
```

Example URL:

`/shop/electronics/101`

Output:

```text
Category: electronics
Product ID: 101
```

---

## 7. Catch-All Routes

Sometimes you need to capture multiple URL segments.

Next.js provides catch-all routes using `[...slug]`.

### Folder Structure

```text
app/
└── docs/
    └── [...slug]/
        └── page.js
```

### Example

```jsx
export default async function DocsPage({ params }) {
  const { slug } = await params;

  return (
    <main>
      <h1>Documentation</h1>
      <p>{slug.join(" / ")}</p>
    </main>
  );
}
```

Example URLs:

- `/docs/getting-started`
- `/docs/react/components`
- `/docs/nextjs/routing/dynamic-routes`

The `slug` value is an array.

For example:

```js
["nextjs", "routing", "dynamic-routes"]
```

### Optional Catch-All Routes

You can also use `[[...slug]]`.

```text
app/
└── docs/
    └── [[...slug]]/
        └── page.js
```

The difference:

| Route | Matches `/docs`? | Matches `/docs/a/b`? |
|---|---|---|
| `[...slug]` | No | Yes |
| `[[...slug]]` | Yes | Yes |

---

## 8. Navigation Using Link

In Next.js, use the built-in `Link` component for navigation.

It provides client-side navigation and helps avoid unnecessary full-page reloads.

### Example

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

### Dynamic Navigation

You can also navigate to dynamic routes.

```jsx
import Link from "next/link";

export default function Products() {
  const products = [
    { id: 1, name: "Laptop" },
    { id: 2, name: "Mobile" },
  ];

  return (
    <div>
      {products.map((product) => (
        <div key={product.id}>
          <h2>{product.name}</h2>

          <Link href={`/products/${product.id}`}>
            View Product
          </Link>
        </div>
      ))}
    </div>
  );
}
```

---

## 9. Programmatic Navigation

Sometimes you need to navigate after an action.

For example:

- After login
- After submitting a form
- After creating a product
- After completing checkout

You can use `useRouter()` from `next/navigation`.

### Example

```jsx
"use client";

import { useRouter } from "next/navigation";

export default function LoginButton() {
  const router = useRouter();

  function handleLogin() {
    // Perform login logic here

    router.push("/dashboard");
  }

  return (
    <button onClick={handleLogin}>
      Login
    </button>
  );
}
```

### Important Router Methods

| Method | Purpose |
|---|---|
| `router.push()` | Navigate to another route |
| `router.replace()` | Navigate without adding a history entry |
| `router.back()` | Go to previous page |
| `router.forward()` | Go to next page |
| `router.refresh()` | Refresh the current route's server-rendered data |

---

## 10. Layouts

Layouts allow you to share UI between multiple pages.

For example, your website may have:

- Navbar
- Sidebar
- Footer

Instead of repeating these components on every page, create a shared layout.

### Real-World Analogy

Imagine a hotel.

Every room has the same building structure:

- Main entrance
- Hallway
- Electricity system

But each room has different furniture.

A layout provides the shared structure, while each page provides its own content.

### Folder Structure

```text
app/
├── layout.js
├── page.js
├── about/
│   └── page.js
└── contact/
    └── page.js
```

### Root Layout Example

`app/layout.js`

```jsx
export const metadata = {
  title: "My Website",
  description: "My Next.js website",
};

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <header>
          <h2>My Website</h2>
        </header>

        <main>{children}</main>

        <footer>
          <p>Copyright 2027</p>
        </footer>
      </body>
    </html>
  );
}
```

The `children` property represents the current page.

### Nested Layouts

You can also create layouts for specific sections.

```text
app/
├── layout.js
├── page.js
└── dashboard/
    ├── layout.js
    ├── page.js
    ├── profile/
    │   └── page.js
    └── settings/
        └── page.js
```

`app/dashboard/layout.js`

```jsx
export default function DashboardLayout({ children }) {
  return (
    <div>
      <aside>
        <h2>Dashboard Sidebar</h2>
      </aside>

      <section>
        {children}
      </section>
    </div>
  );
}
```

All dashboard pages share this layout.

---

## 11. Route Groups

Route groups help organize your application without changing the URL.

They use parentheses around folder names.

### Folder Structure

```text
app/
├── (marketing)/
│   ├── about/
│   │   └── page.js
│   └── contact/
│       └── page.js
│
├── (dashboard)/
│   ├── dashboard/
│   │   └── page.js
│   └── profile/
│       └── page.js
│
└── page.js
```

### Resulting URLs

| File | URL |
|---|---|
| `(marketing)/about/page.js` | `/about` |
| `(marketing)/contact/page.js` | `/contact` |
| `(dashboard)/dashboard/page.js` | `/dashboard` |
| `(dashboard)/profile/page.js` | `/profile` |

Notice that the route group name does not appear in the URL.

### Why Use Route Groups?

Imagine a large application with two sections:

- Marketing website
- Admin dashboard

You can organize them separately and even provide different layouts.

Route groups are useful for organizing large applications.

---

## 12. Loading UI

Next.js provides a special file called `loading.js`.

It displays a loading interface while a route segment's content is loading.

### Folder Structure

```text
app/
└── dashboard/
    ├── loading.js
    └── page.js
```

### Example

`app/dashboard/loading.js`

```jsx
export default function Loading() {
  return (
    <div>
      <h2>Loading Dashboard...</h2>
      <p>Please wait.</p>
    </div>
  );
}
```

### Real-World Use Cases

- Loading dashboards
- Loading product details
- Loading blog articles
- Loading search results

You can also use React Suspense for more granular loading states.

---

## 13. Error Handling

Next.js provides a special file called `error.js`.

It allows you to display a fallback UI when an error occurs inside a route segment.

### Folder Structure

```text
app/
└── dashboard/
    ├── error.js
    └── page.js
```

### Example

```jsx
"use client";

export default function Error({ error, reset }) {
  return (
    <div>
      <h2>Something went wrong!</h2>

      <p>{error.message}</p>

      <button onClick={() => reset()}>
        Try Again
      </button>
    </div>
  );
}
```

### Important

- `error.js` must be a Client Component.
- `reset()` attempts to recover by rerendering the affected segment.
- Errors in a layout are handled by an error boundary in its parent segment.

---

## 14. Not Found Pages

Next.js provides a special file called `not-found.js`.

It displays a custom 404 page when a route does not exist or when you explicitly call `notFound()`.

### Example

`app/not-found.js`

```jsx
import Link from "next/link";

export default function NotFound() {
  return (
    <main>
      <h1>404 - Page Not Found</h1>

      <p>Sorry, this page does not exist.</p>

      <Link href="/">
        Go Home
      </Link>
    </main>
  );
}
```

### Using notFound()

You can also trigger a not-found page manually.

```jsx
import { notFound } from "next/navigation";

export default async function ProductPage({ params }) {
  const { id } = await params;

  const product = await getProduct(id);

  if (!product) {
    notFound();
  }

  return (
    <h1>{product.name}</h1>
  );
}
```

This is useful when a dynamic route exists but the requested resource cannot be found.

---

## 15. Route Handlers

Route Handlers allow you to create backend API endpoints inside the App Router.

They use a special file called `route.js`.

### Folder Structure

```text
app/
└── api/
    └── users/
        └── route.js
```

### Example

`app/api/users/route.js`

```jsx
export async function GET() {
  return Response.json([
    { id: 1, name: "John" },
    { id: 2, name: "Sarah" },
  ]);
}
```

Visit:

`localhost:3000/api/users`

You will receive a JSON response.

### Supported HTTP Methods

```jsx
export async function GET() {
  return Response.json({ message: "GET request" });
}

export async function POST() {
  return Response.json({ message: "POST request" });
}

export async function PUT() {
  return Response.json({ message: "PUT request" });
}

export async function DELETE() {
  return Response.json({ message: "DELETE request" });
}
```

Other supported methods include `PATCH`, `HEAD`, and `OPTIONS`.

### Real-World Use Cases

- User registration
- Login endpoints
- Product management
- Database operations
- Payment integrations

---

## 16. Parallel Routes

Parallel Routes allow you to render multiple pages or sections simultaneously within the same layout.

They use named slots with the `@folder` convention.

### Folder Structure

```text
app/
└── dashboard/
    ├── layout.js
    ├── page.js
    ├── @analytics/
    │   └── page.js
    └── @activity/
        └── page.js
```

### Layout Example

`app/dashboard/layout.js`

```jsx
export default function DashboardLayout({
  children,
  analytics,
  activity,
}) {
  return (
    <div>
      <main>{children}</main>

      <section>
        {analytics}
      </section>

      <section>
        {activity}
      </section>
    </div>
  );
}
```

### Real-World Use Cases

- Analytics dashboards
- Multiple dashboard widgets
- Independent page sections
- Complex interfaces with different loading states

---

## 17. Intercepting Routes

Intercepting Routes allow you to display another route within the current layout without performing a full navigation to its normal page presentation.

They are useful for modal experiences.

### Real-World Example

Imagine an e-commerce website.

You are browsing products:

`/products`

When you click a product, its details appear in a modal.

But when you directly visit:

`/products/123`

You see the full product details page.

This is a common use case for Intercepting Routes.

### Folder Structure Example

```text
app/
├── products/
│   ├── page.js
│   └── [id]/
│       └── page.js
│
└── @modal/
    └── (.)products/
        └── [id]/
            └── page.js
```

Intercepting route conventions include:

- `(.)` — Same level
- `(..)` — One level above
- `(..)(..)` — Two levels above
- `(...)` — From the root app directory

These conventions are based on route segments, not the number of physical folders.

---

## 18. Useful Routing Hooks

Next.js provides routing hooks through `next/navigation`.

These hooks are useful inside Client Components.

### useRouter()

Used for programmatic navigation.

```jsx
"use client";

import { useRouter } from "next/navigation";

export default function Example() {
  const router = useRouter();

  return (
    <button onClick={() => router.push("/about")}>
      Go to About
    </button>
  );
}
```

### usePathname()

Returns the current URL pathname.

```jsx
"use client";

import { usePathname } from "next/navigation";

export default function CurrentPath() {
  const pathname = usePathname();

  return <p>Current path: {pathname}</p>;
}
```

### useSearchParams()

Reads URL query parameters.

```jsx
"use client";

import { useSearchParams } from "next/navigation";

export default function Search() {
  const searchParams = useSearchParams();

  const query = searchParams.get("q");

  return <p>Search: {query}</p>;
}
```

Example URL:

`/search?q=nextjs`

Output:

`Search: nextjs`

### useParams()

Reads dynamic route parameters.

```jsx
"use client";

import { useParams } from "next/navigation";

export default function Product() {
  const params = useParams();

  return <p>Product ID: {params.id}</p>;
}
```

For URL:

`/products/123`

Output:

`Product ID: 123`

---

## 19. Real-World Project Structure

Here is an example of a more organized Next.js e-commerce application.

```text
app/
├── layout.js
├── page.js
├── globals.css
│
├── (marketing)/
│   ├── about/
│   │   └── page.js
│   └── contact/
│       └── page.js
│
├── products/
│   ├── page.js
│   └── [id]/
│       └── page.js
│
├── dashboard/
│   ├── layout.js
│   ├── page.js
│   ├── loading.js
│   ├── error.js
│   ├── profile/
│   │   └── page.js
│   └── settings/
│       └── page.js
│
└── api/
    └── products/
        └── route.js

components/
├── Navbar.js
├── Footer.js
├── Sidebar.js
└── ProductCard.js

lib/
└── db.js
```

This structure separates:

- Pages and routes
- Shared layouts
- Reusable components
- Backend API endpoints
- Database utilities

---

## 20. Routing Best Practices

1. Use App Router for new Next.js applications.
2. Use `Link` for normal navigation.
3. Use `useRouter()` for programmatic navigation.
4. Use dynamic routes for products, users, and blog posts.
5. Use layouts to share UI.
6. Use route groups to organize large applications.
7. Add loading states for slow pages.
8. Handle errors with `error.js`.
9. Use `not-found.js` for missing pages.
10. Keep reusable components outside the `app` directory when appropriate.

---

## 21. Practice Projects

Try building these projects to understand routing:

### Project 1: Personal Portfolio

Routes:

- `/`
- `/about`
- `/projects`
- `/contact`

### Project 2: Blog Website

Routes:

- `/`
- `/blog`
- `/blog/[slug]`
- `/categories/[category]`

### Project 3: E-commerce Website

Routes:

- `/`
- `/products`
- `/products/[id]`
- `/categories/[category]`
- `/cart`
- `/dashboard`

### Project 4: Admin Dashboard

Routes:

- `/dashboard`
- `/dashboard/users`
- `/dashboard/products`
- `/dashboard/settings`

---

## 22. Final Revision

| Concept | Purpose |
|---|---|
| App Router | Modern Next.js routing system |
| `page.js` | Creates a page |
| `layout.js` | Creates shared layouts |
| `[id]` | Dynamic route |
| `[...slug]` | Catch-all route |
| `[[...slug]]` | Optional catch-all route |
| `Link` | Navigate between pages |
| `useRouter` | Programmatic navigation |
| `loading.js` | Loading UI |
| `error.js` | Error UI |
| `not-found.js` | 404 UI |
| `route.js` | Backend API endpoint |
| `(group)` | Organize routes without changing URLs |
| `@folder` | Parallel route slot |
| `(.)folder` | Intercepting route |

## 23. Official Documentation

Continue learning from the official Next.js documentation:

- [Next.js App Router](https://nextjs.org/docs/app)
- [Defining Routes](https://nextjs.org/docs/app/getting-started/layouts-and-pages)
- [Dynamic Routes](https://nextjs.org/docs/app/api-reference/file-conventions/dynamic-routes)
- [Link Component](https://nextjs.org/docs/app/api-reference/components/link)
- [Layouts](https://nextjs.org/docs/app/api-reference/file-conventions/layout)
- [Loading UI](https://nextjs.org/docs/app/api-reference/file-conventions/loading)
- [Route Handlers](https://nextjs.org/docs/app/getting-started/route-handlers)

**Final Tip:** Don't just memorize routing conventions. Build a small blog application and implement each routing concept yourself. That's the best way to understand how Next.js routing works.

Happy Coding!
