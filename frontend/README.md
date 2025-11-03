# 🛍️ ScorpionEcom - Modern E-Commerce Platform

A full-stack e-commerce application built with cutting-edge web technologies, delivering a seamless shopping experience with a responsive frontend and robust backend infrastructure.

## ✨ Features

- **Product Catalog** - Browse and filter products by categories
- **Shopping Cart** - Add/remove items with persistent state management
- **Search Functionality** - Find products quickly with our powerful search
- **Product Filtering** - Filter by categories and other attributes
- **Payment Integration** - Secure payment processing with form validation
- **Shipping Management** - Streamlined shipping and delivery options
- **Responsive Design** - Mobile-first UI built with Tailwind CSS
- **Type-Safe** - Full TypeScript support throughout the stack

## 🏗️ Tech Stack

### Frontend
- **Framework**: [Next.js 16](https://nextjs.org/) - React framework with SSR & SSG
- **Language**: [TypeScript 5](https://www.typescriptlang.org/)
- **Styling**: [Tailwind CSS 4](https://tailwindcss.com/) + PostCSS
- **State Management**: [Zustand](https://zustand-demo.vercel.app/) - Lightweight state management
- **Forms**: [React Hook Form](https://react-hook-form.com/) - Performant form handling
- **Validation**: [Zod](https://zod.dev/) - TypeScript-first schema validation
- **Icons**: [Lucide React](https://lucide.dev/) - Beautiful icon library
- **Notifications**: [React Toastify](https://fkhadra.github.io/react-toastify/introduction) - Toast notifications

### Backend
- Coming soon! 🚀

## 📁 Project Structure

```
.
├── README.md
├── app
│   ├── cart
│   │   └── page.tsx
│   ├── favicon.ico
│   ├── globals.css
│   ├── layout.tsx
│   ├── page.tsx
│   └── products
│       ├── [id]
│       └── page.tsx
├── bun.lock
├── components
│   ├── Categories.tsx
│   ├── Filter.tsx
│   ├── Footer.tsx
│   ├── Navbar.tsx
│   ├── PaymentForm.tsx
│   ├── ProductCard.tsx
│   ├── ProductInteraction.tsx
│   ├── ProductList.tsx
│   ├── SearchBar.tsx
│   ├── ShippingForm.tsx
│   └── ShoppingCartIcon.tsx
├── eslint.config.mjs
├── next-env.d.ts
├── next.config.ts
├── package.json
├── postcss.config.mjs
├── public
│   ├── cards.png
│   ├── featured.png
│   ├── klarna.png
│   ├── logo.png
│   ├── products
│   │   ├── 1g.png
│   │   ├── 1gr.png
│   │   ├── 1p.png
│   │   ├── 2g.png
│   │   ├── 2gr.png
│   │   ├── 3b.png
│   │   ├── 3bl.png
│   │   ├── 3gr.png
│   │   ├── 4p.png
│   │   ├── 4w.png
│   │   ├── 5bl.png
│   │   ├── 5o.png
│   │   ├── 5r.png
│   │   ├── 6g.png
│   │   ├── 6w.png
│   │   ├── 7g.png
│   │   ├── 7p.png
│   │   ├── 8b.png
│   │   └── 8gr.png
│   └── stripe.png
├── stores
│   └── cartStore.ts
├── tsconfig.json
└── types.ts
```


## 🚀 Getting Started

### Prerequisites
- [Bun](https://bun.sh/) - Fast JavaScript runtime and package manager
- Node.js 18+ (if using npm/yarn)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/specialbrocoli/scorpion-ecom.git
   cd scorpion-ecom
    
2. ### Start the developmment server
    ```sh
        bun run dev

3. ### Open your browser
    ```js
        htts://localhost:3000