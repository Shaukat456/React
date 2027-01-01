---
title: "Next.js Rendering Strategies"
description: "Learn CSR, SSR, SSG, ISR, and PPR with simple analogies, code examples, and real-world use cases."
---

# Next.js Rendering Strategies

Rendering is one of the most important concepts in Next.js.

Before learning Server Components, Client Components, SSR, SSG, or ISR, understand one simple question:

**Where and when should your website's HTML be generated?**

Imagine you own a restaurant. Customers visit your restaurant and order food. You have different ways to prepare and serve that food.

Websites work similarly.

Let's understand each rendering strategy using simple analogies.

## 1. What is Rendering?

Rendering means converting React components into HTML that the browser can display.

For example, imagine someone visits your website and requests a product page.

Your application needs to prepare that page and show it to the visitor.

There are different ways to accomplish this.

## 2. CSR — Client-Side Rendering

**CSR means Client-Side Rendering.**

In CSR, the browser executes JavaScript to render the page.

The server sends the required JavaScript and an HTML document. The browser executes the JavaScript and displays the content.

### Restaurant Analogy

Imagine visiting a restaurant where the waiter gives you an empty plate and ingredients.

You prepare the food yourself.

The restaurant provides the ingredients, but you do the cooking.

That's similar to CSR.

### How It Works

1. User opens the website.
2. Server sends HTML and JavaScript.
3. Browser downloads and executes JavaScript.
4. React renders the content.
5. User sees the page.

### Next.js Example

```jsx
"use client";

import { useEffect, useState } from "react";

export default function Products() {
  const [products, setProducts] = useState([]);

  useEffect(() => {
    fetch("/api/products")
      .then((res) => res.json())
      .then(setProducts);
  }, []);

  return (
    <div>
      <h1>Products</h1>

      {products.map((product) => (
        <p key={product.id}>
          {product.name}
        </p>
      ))}
    </div>
  );
}
```

### Real-World Use Cases

- Admin dashboards
- Shopping cart interfaces
- Interactive calculators
- User settings
- Interactive data visualizations

### When Should You Use CSR?

Use CSR when:

- Your page requires frequent user interaction.
- You need browser APIs.
- The content doesn't need to be included in the initial server-rendered HTML.
- You are building highly interactive interfaces.

---

## 3. SSR — Server-Side Rendering

**SSR means Server-Side Rendering.**

The server generates HTML when a user requests a page.

The browser receives the rendered HTML and displays it.

### Restaurant Analogy

Imagine visiting a restaurant.

You order food, and the chef prepares it fresh after receiving your order.

Every customer gets food prepared for their particular request.

That's SSR.

### How It Works

1. User requests a page.
2. Server receives the request.
3. Server fetches the required data.
4. Server generates HTML.
5. Browser receives and displays the HTML.

### Next.js Example

```jsx
export const dynamic = "force-dynamic";

export default async function ProductsPage() {
  const response = await fetch(
    "https://example.com/api/products",
    {
      cache: "no-store",
    }
  );

  const products = await response.json();

  return (
    <main>
      <h1>Latest Products</h1>

      {products.map((product) => (
        <p key={product.id}>
          {product.name}
        </p>
      ))}
    </main>
  );
}
```

Here:

- `async` allows the component to fetch data.
- `cache: "no-store"` opts out of caching for this request.
- `dynamic = "force-dynamic"` makes the route render dynamically for requests.

### Real-World Use Cases

- Personalized account pages
- User order history
- Live inventory information
- Frequently changing product information
- Request-specific pages

### When Should You Use SSR?

Use SSR when:

- You need fresh data on every request.
- Content depends on the current user.
- Content depends on request information.
- You want server-rendered HTML containing current data.

---

## 4. SSG — Static Site Generation

**SSG means Static Site Generation.**

In SSG, HTML is generated during the build process instead of being generated separately for every visitor.

The generated HTML can be served to many visitors.

### Restaurant Analogy

Imagine a bakery.

The baker prepares hundreds of cookies in the morning and puts them on display.

When customers arrive, they simply pick up the already-prepared cookies.

Nobody needs to bake a new cookie for every customer.

That's SSG.

### How It Works

1. Developer builds the application.
2. Next.js fetches the required data.
3. Next.js generates HTML during the build.
4. Generated pages are stored as static output.
5. Visitors receive the pre-generated pages.

### Next.js Example

```jsx
export default async function BlogPage() {
  const response = await fetch(
    "https://example.com/api/blogs",
    {
      cache: "force-cache",
    }
  );

  const blogs = await response.json();

  return (
    <main>
      <h1>Our Blog</h1>

      {blogs.map((blog) => (
        <article key={blog.id}>
          <h2>{blog.title}</h2>
          <p>{blog.description}</p>
        </article>
      ))}
    </main>
  );
}
```

This example uses cacheable data. With no dynamic dependencies and suitable configuration, Next.js can prerender the route at build time.

### Real-World Use Cases

- Documentation websites
- Personal portfolios
- Company websites
- Blog articles
- About pages
- Landing pages

### When Should You Use SSG?

Use SSG when:

- Content doesn't change frequently.
- Pages can be generated before visitors arrive.
- You want fast page delivery.
- The same content can be shared with many users.

---

## 5. ISR — Incremental Static Regeneration

**ISR means Incremental Static Regeneration.**

ISR allows you to regenerate previously generated static pages after deployment.

You get the performance benefits of static pages while allowing content to be updated without rebuilding the entire application.

### Restaurant Analogy

Imagine a bakery that prepares cookies every morning.

Instead of waiting until the next morning, the bakery periodically refreshes its cookie supply.

When new cookies are needed, the bakery prepares another batch.

That's ISR.

### How It Works

1. Next.js generates a page.
2. Visitors receive the cached page.
3. The revalidation period expires.
4. A later request can trigger revalidation.
5. Next.js regenerates the page with updated data.

### Next.js Example

```jsx
export default async function ProductsPage() {
  const response = await fetch(
    "https://example.com/api/products",
    {
      next: {
        revalidate: 60,
      },
    }
  );

  const products = await response.json();

  return (
    <main>
      <h1>Products</h1>

      {products.map((product) => (
        <p key={product.id}>
          {product.name}
        </p>
      ))}
    </main>
  );
}
```

Here:

```jsx
next: {
  revalidate: 60,
}
```

This tells Next.js that the cached data can be revalidated after 60 seconds.

**Important:** Revalidation is not an exact timer. A request after the interval can trigger a refresh. Visitors may receive stale content while regeneration happens.

### Real-World Use Cases

- News websites
- E-commerce product pages
- Blog websites
- Restaurant menus
- Travel websites
- Public event listings

### When Should You Use ISR?

Use ISR when:

- Content changes occasionally.
- You don't need fresh data on every request.
- You want static performance.
- You want to refresh content without rebuilding the whole application.

---

## 6. PPR — Partial Prerendering

**PPR means Partial Prerendering.**

PPR combines a pre-rendered page shell with dynamic content that can be streamed when it is ready.

It is an advanced rendering approach whose availability and configuration depend on your Next.js version.

### Restaurant Analogy

Imagine a restaurant where the tables, decorations, and menus are already prepared.

When customers arrive, the staff only prepares the fresh food that each customer ordered.

That's similar to PPR.

- Static page shell = Prepared restaurant.
- Dynamic section = Fresh food.
- Streaming = Serving each part as soon as it is ready.

### Example Concept

Imagine an e-commerce website.

**Static content:**

- Website navigation
- Logo
- Product category headings
- Footer

**Dynamic content:**

- Personalized recommendations
- User-specific information
- Live availability

The static shell can appear immediately while dynamic sections load separately.

Related Next.js concepts include Suspense and streaming.

---

## 7. Compare All Rendering Strategies

| Strategy | When Rendering Happens | Best Use Case |
|---|---|---|
| CSR | In the browser | Interactive dashboards |
| SSR | On every request | Fresh, personalized data |
| SSG | During build time | Blogs and documentation |
| ISR | Static generation with revalidation | Product listings and news |
| PPR | Static shell plus dynamic sections | Mixed static and dynamic pages |

---

## 8. Real-World Example: E-commerce Website

Imagine you're building an online shopping website.

Should every page use the same rendering strategy?

No!

Different pages have different requirements.

### Homepage

**Recommended: SSG or ISR**

Why?

- Marketing content doesn't change frequently.
- Featured products can be refreshed periodically.
- The page can be delivered quickly.

### Product Listing Page

**Recommended: ISR or dynamic rendering**

Why?

- Product information may change.
- Categories and listings can be cached.
- Search filters may require interactive client-side behavior.

### Product Detail Page

**Recommended: ISR or SSR**

Why?

- Product descriptions can be cached.
- Pricing and availability may require fresh information.
- Some information may depend on the current request.

### Shopping Cart

**Recommended: Client Components**

Why?

- Users change quantities.
- Products can be added and removed.
- The interface needs interactive state.

### User Dashboard

**Recommended: SSR with Client Components**

Why?

- User-specific information can be fetched securely on the server.
- Interactive dashboard widgets can run in the browser.

The important lesson is that real-world applications combine different rendering strategies.

---

## 9. Rendering vs Server Components and Client Components

Beginners often confuse these concepts.

They are related, but they are not the same.

### Server Components

- Execute on the server.
- Can fetch data directly.
- Don't send their component JavaScript to the browser for execution.
- Are the default in the Next.js App Router.

### Client Components

- Can use React hooks such as `useState` and `useEffect`.
- Can handle browser interactions.
- Their JavaScript is sent to the browser.
- Can still be prerendered into HTML during an initial page load.

**Important:** `"use client"` does NOT automatically mean CSR.

A Client Component can participate in server prerendering and then become interactive through hydration.

---

## 10. Quick Revision

Remember these restaurant analogies:

- **CSR:** You cook the food yourself.
- **SSR:** The chef cooks when you order.
- **SSG:** Food is prepared before customers arrive.
- **ISR:** Prepared food is refreshed periodically.
- **PPR:** The restaurant is prepared, but some food is made fresh.

### Which Strategy Should You Choose?

| Your Requirement | Consider |
|---|---|
| Highly interactive UI | CSR |
| Fresh data on every request | SSR |
| Mostly static content | SSG |
| Static content with periodic updates | ISR |
| Static and dynamic content together | PPR |

---

## 11. Test Your Knowledge

### Question 1

You are building a documentation website. Content rarely changes.

Which strategy makes sense?

- A. CSR
- B. SSR
- C. SSG
- D. ISR

**Answer:** C. SSG

Why? SSG generates pages ahead of time, making it a good fit for mostly static documentation.

### Question 2

You are building a page that must show fresh user-specific account information on each request.

Which strategy is suitable?

- A. SSG
- B. SSR
- C. ISR
- D. CSR only

**Answer:** B. SSR

Why? SSR can retrieve request-specific information on the server before returning the rendered page.

### Question 3

Your product pages are mostly static, but you want them to refresh periodically.

What should you consider?

- A. CSR
- B. ISR
- C. SSG without revalidation
- D. None

**Answer:** B. ISR

Why? ISR supports cached static output with background revalidation.

### Question 4

A user clicks a button to increase a shopping cart quantity.

Which approach handles this interaction?

- A. CSR with client state
- B. SSG alone
- C. ISR alone
- D. Build-time rendering

**Answer:** A. CSR with client state

Why? Interactive browser state is handled using Client Components and React state.

---

## 12. Final Advice

There is no universally best rendering strategy.

Choose based on:

1. How frequently your data changes.
2. Whether content is personalized.
3. Whether the page needs fresh information.
4. How interactive the page needs to be.
5. Whether the content can be cached.

The best Next.js applications use the right rendering approach for each part of the application.

## Further Learning

Official Next.js Documentation:

- [Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
- [Incremental Static Regeneration](https://nextjs.org/docs/app/guides/incremental-static-regeneration)
- [Next.js Rendering](https://nextjs.org/docs/app)
- [Streaming](https://nextjs.org/docs/app/guides/streaming)

Happy Coding!
