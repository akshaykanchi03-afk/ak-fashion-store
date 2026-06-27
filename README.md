# AK Fashion Store - Premium Fashion Portfolio Website

A stunning 3D portfolio website for AK Fashion Store with glassmorphism aesthetic, product upload functionality, and premium UI design.

![AK Store](https://images.unsplash.com/photo-1441986300917-64674bd600d8?w=800&h=400&fit=crop)

## 🌟 Features

### Customer Features
- **Beautiful Hero Section** - Full-screen video background with glassmorphism overlay
- **Product Gallery** - Stunning product cards with 3D hover effects
- **Category Showcase** - Visual category browsing with gradient overlays
- **About Section** - Store story with stats and features
- **Contact Form** - Full contact form with multiple contact options
- **Responsive Design** - Works perfectly on all devices

### Admin Features
- **Product Upload** - Upload images directly from your device
- **Product Management** - Add, edit, and delete products
- **External Links** - Add Meesho, Amazon, Flipkart product links
- **Category Selection** - Multiple fashion categories
- **Price Management** - Selling price and original price with auto-discount calculation
- **New Arrival Toggle** - Mark products as new arrivals
- **Stats Dashboard** - View total products, new arrivals, average discount, total value

## 🛠️ Tech Stack

- **Frontend**: React 19 + TypeScript
- **Build Tool**: Vite
- **Styling**: Tailwind CSS v4
- **Animations**: Framer Motion
- **Icons**: Lucide React
- **Routing**: React Router DOM
- **Storage**: LocalStorage (for product persistence)

## 📁 Project Structure

```
ak-fashion-store/
├── public/
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── Hero.tsx
│   │   ├── Navbar.tsx
│   │   ├── HeroBadge.tsx
│   │   ├── BottomLeftCard.tsx
│   │   ├── BottomRightCorner.tsx
│   │   ├── Products.tsx
│   │   ├── Categories.tsx
│   │   ├── About.tsx
│   │   ├── Contact.tsx
│   │   └── Footer.tsx
│   ├── pages/
│   │   └── Admin.tsx
│   ├── context/
│   │   └── ProductContext.tsx
│   ├── hooks/
│   │   └── useProducts.ts
│   ├── types/
│   │   └── product.ts
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
├── tailwind.config.js
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ installed
- npm or yarn package manager

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/ak-fashion-store.git
cd ak-fashion-store
```

2. **Install dependencies**
```bash
npm install
```

3. **Start development server**
```bash
npm run dev
```

4. **Build for production**
```bash
npm run build
```

5. **Preview production build**
```bash
npm run preview
```

## 💻 Usage

### Accessing the Store
- **Main Store**: Visit `/` route
- **Admin Panel**: Visit `/admin` route

### Uploading Products

1. Click **"Upload Products"** button (navbar or floating button)
2. In Admin Panel, click **"Add Product"**
3. Upload product image from your device
4. Fill in product details:
   - Product Name
   - Category
   - Selling Price
   - Original Price
   - Product Link (Meesho/Amazon/Flipkart URL)
   - Description
5. Toggle **"Mark as New Arrival"** if needed
6. Click **"Add Product"** to save

### Managing Products
- **Edit**: Click the edit icon on any product card
- **Delete**: Click the delete icon to remove a product
- **View**: Toggle between grid and list view modes

## 🎨 Design Features

- **Glassmorphism**: Frosted glass effect with backdrop blur
- **3D Effects**: Hover animations with depth
- **Gradient Accents**: Pink to purple gradient theme
- **Smooth Animations**: Framer Motion powered transitions
- **Custom Typography**: Helvetica Regular font
- **Responsive Layout**: Mobile-first design approach

## 📱 Responsive Breakpoints

- **Mobile**: < 640px
- **Tablet**: 640px - 1024px
- **Desktop**: > 1024px

## 🔧 Configuration

### Environment Variables
No environment variables required for basic usage.

### Customization
- **Colors**: Modify gradient colors in `src/index.css`
- **Categories**: Update categories list in `src/pages/Admin.tsx`
- **Default Products**: Modify in `src/hooks/useProducts.ts`

## 📦 Deployment

### Deploy to Vercel
```bash
npm run build
# Upload dist folder to Vercel
```

### Deploy to Netlify
```bash
npm run build
# Upload dist folder to Netlify
```

### Deploy to GitHub Pages
```bash
npm run build
# Push dist folder to gh-pages branch
```

## 🔐 Pinterest Verification

Pinterest domain verification meta tag is included:
```html
<meta name="p:domain_verify" content="23e62fffa03d12ad43790361fad3adbc"/>
```

## 📄 License

MIT License - Feel free to use this project for personal or commercial purposes.

## 👨‍💻 Author

**AK Store**
- Fashion Portfolio Website
- Premium Quality Products

## 🙏 Acknowledgments

- Design inspired by modern e-commerce platforms
- Icons by Lucide
- Animations by Framer Motion
- Stock images from Unsplash

---

**Made with ❤️ for AK Fashion Store**