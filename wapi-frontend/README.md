# Wapi Frontend

A modern, responsive React application for finding stores and products in Dar es Salaam, Tanzania. Built with React, TypeScript, Tailwind CSS, and React Query.

## 🚀 Features

- **🌍 Location-based Search**: Find nearby stores using GPS location
- **🔍 Smart Search**: Real-time search with autocomplete suggestions
- **❤️ Favorites System**: Save favorite stores and products locally
- **🌙 Dark Mode**: Toggle between light, dark, and system themes
- **🌐 Multi-language**: Support for English and Kiswahili
- **📱 Responsive Design**: Mobile-first design that works on all devices
- **⚡ Fast Performance**: Optimized with React Query caching and lazy loading
- **♿ Accessible**: Built with accessibility best practices

## 🛠️ Tech Stack

- **React 18** with TypeScript
- **Vite** for fast development and building
- **Tailwind CSS** for styling
- **React Query** for data fetching and caching
- **React Router v6** for navigation
- **React i18next** for internationalization
- **Heroicons** for icons
- **React Toastify** for notifications

## 📋 Prerequisites

- Node.js 16+ 
- npm or yarn
- Wapi Backend API running (see backend README)

## 🔧 Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd wapi-frontend
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Set up environment variables**:
   ```bash
   cp .env.example .env
   ```
   
   Update `.env` with your backend API URL:
   ```env
   VITE_API_BASE_URL=http://127.0.0.1:8000/api
   ```

4. **Start the development server**:
   ```bash
   npm run dev
   ```

5. **Open your browser**:
   Navigate to `http://localhost:3000`

## 🏗️ Project Structure

```
src/
├── api/                 # API client and React Query hooks
│   ├── client.ts       # Axios configuration
│   ├── types.ts        # TypeScript types
│   ├── stores.ts       # Store-related API calls
│   └── search.ts       # Search API calls
├── components/         # Reusable UI components
│   ├── ui/            # Basic UI components (Button, Input, etc.)
│   ├── Header.tsx     # App header
│   ├── Layout.tsx     # Main layout wrapper
│   └── ...
├── hooks/             # Custom React hooks
│   ├── useLocation.ts # Geolocation hook
│   ├── useFavorites.ts# Favorites management
│   └── useDarkMode.ts # Theme management
├── i18n/              # Internationalization
│   ├── config.ts      # i18n configuration
│   └── locales/       # Translation files
├── pages/             # Page components
│   ├── HomePage.tsx   # Main landing page
│   ├── FavoritesPage.tsx
│   └── ...
├── App.tsx            # Root component
└── main.tsx           # Entry point
```

## 🌐 API Integration

The frontend connects to the Wapi Backend API for:

- **Stores**: List, search, and view store details
- **Products**: Browse products by store and category
- **Search**: Combined search with location filtering
- **Autocomplete**: Smart search suggestions

### Example API Usage

```typescript
import { useStores } from '@/api/stores'

function StoreList() {
  const { data: stores, isLoading, error } = useStores({
    lat: -6.8045,
    lon: 39.2828,
    radius_km: 2
  })

  if (isLoading) return <LoadingSpinner />
  if (error) return <ErrorMessage />

  return (
    <div>
      {stores.map(store => (
        <StoreCard key={store.id} store={store} />
      ))}
    </div>
  )
}
```

## 🎨 Styling

The app uses Tailwind CSS with a custom design system:

- **Colors**: Primary (blue), secondary (green), accent (yellow)
- **Typography**: Inter font family
- **Components**: Consistent spacing, shadows, and transitions
- **Dark Mode**: Automatic theme switching with system preference

### Custom CSS Classes

```css
.btn-primary     /* Primary button style */
.btn-secondary   /* Secondary button style */
.card           /* Card container */
.input-field    /* Form input style */
```

## 🌍 Internationalization

The app supports multiple languages using react-i18next:

- **English** (default)
- **Kiswahili** (Swahili)

### Adding Translations

1. Add new keys to `src/i18n/locales/en.json`
2. Add corresponding translations to `src/i18n/locales/sw.json`
3. Use in components:

```typescript
import { useTranslation } from 'react-i18next'

function MyComponent() {
  const { t } = useTranslation()
  
  return <h1>{t('app.name')}</h1>
}
```

## 📱 Features in Detail

### Location Services
- Automatic GPS location detection
- Manual location input fallback
- Distance-based store filtering
- Location permission handling

### Search & Filtering
- Real-time search as you type
- Autocomplete suggestions
- Category filtering
- Price range filtering
- Sort by distance, price, rating

### Favorites System
- Local storage persistence
- Add/remove stores and products
- Favorites counter in navigation
- Dedicated favorites page

### Responsive Design
- Mobile-first approach
- Bottom navigation on mobile
- Sidebar navigation on desktop
- Touch-friendly interactions

## 🔧 Development

### Available Scripts

```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run preview      # Preview production build
npm run lint         # Run ESLint
npm run test         # Run tests
```

### Code Quality

- **TypeScript** for type safety
- **ESLint** for code linting
- **Prettier** for code formatting
- **Husky** for git hooks (if configured)

### Performance Optimizations

- **Lazy loading** for route components
- **React Query** for efficient data caching
- **Image optimization** with proper sizing
- **Bundle splitting** with Vite

## 🚀 Deployment

### Build for Production

```bash
npm run build
```

This creates a `dist/` folder with optimized static files.

### Deploy to Vercel

```bash
npm install -g vercel
vercel --prod
```

### Deploy to Netlify

1. Connect your GitHub repository to Netlify
2. Set build command: `npm run build`
3. Set publish directory: `dist`
4. Add environment variables in Netlify dashboard

### Environment Variables for Production

```env
VITE_API_BASE_URL=https://your-api-domain.com/api
VITE_GOOGLE_MAPS_API_KEY=your-google-maps-key
```

## 🧪 Testing

### Running Tests

```bash
npm run test        # Run all tests
npm run test:watch  # Run tests in watch mode
npm run test:ui     # Run tests with UI
```

### Test Structure

```
src/
├── __tests__/      # Test files
├── components/
│   └── Button.test.tsx
└── hooks/
    └── useLocation.test.ts
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'Add amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Support

For support and questions:
- Check the [API documentation](http://127.0.0.1:8000/docs)
- Open an issue on GitHub
- Contact: support@wapi.co.tz

---

**Built with ❤️ for the Dar es Salaam business community**
