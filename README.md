# 🍽️ Restaurant 3D Food Menu System

An immersive, interactive, and visually rich digital menu system designed to replace traditional paper menus in restaurants. This system allows customers to browse dishes in realistic 3D, customize orders, and place them directly from their table using a tablet.

## ✨ Features

### 🎮 3D Interactive Food Viewer
- High-quality 3D visualization for each dish
- Rotate (360°), zoom-in/out, and pan the model
- Smooth animations using Three.js and React Three Fiber
- Attractive lighting and rendering for premium appearance

### 📱 Digital Menu Interface
- Categorized menu (Starters, Main Course, Desserts, Drinks)
- Search and filter functionality
- Dish description, ingredient list, and nutritional info
- Allergen warnings and chef recommendations

### 🛒 Order Customization
- Spice level selector
- Add/remove ingredients
- Add-on options (extra cheese, toppings, sauces)
- Portion size options

### 🛍️ Cart System & Order Placement
- Full cart system with quantity management
- Real-time price calculation
- Order placement with instant kitchen notification
- Order status tracking

### 💳 Billing Module
- Automatic price calculation
- Taxes and GST included (18%)
- Digital bill display
- Order history

### ⭐ Reviews & Ratings System
- Rate dishes out of 5 stars
- Add comments after completing the meal
- Optional anonymous feedback
- Dashboard for restaurant admin to see feedback

### 👨‍💼 Admin Panel
- Add/update/delete menu items
- Upload 3D models of dishes
- Change prices, categories, and descriptions
- View customer reviews
- Track popular dishes
- View order logs and analytics

## 🛠️ Tech Stack

### Frontend
- **React 19** - UI library
- **TypeScript** - Type safety
- **Vite** - Build tool
- **Three.js / React Three Fiber** - 3D rendering
- **React Router** - Navigation
- **Zustand** - State management
- **Tailwind CSS** - Styling
- **Framer Motion** - Animations
- **React Hot Toast** - Notifications

### Backend
- **Node.js** - Runtime
- **Express** - Web framework
- **MongoDB / In-memory storage** - Data storage
- **CORS** - Cross-origin support

## 📦 Installation

### Prerequisites
- Node.js (v18 or higher)
- npm or yarn

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

The frontend will be available at `http://localhost:5173`

### Backend Setup

```bash
cd backend
npm install
npm start
```

The backend API will be available at `http://localhost:3000`

For development with auto-reload:
```bash
npm run dev
```

## 🚀 Usage

### For Customers

1. **Browse Menu**: Navigate through categories or use search
2. **View 3D**: Click "View 3D" on any dish to see it in 3D
3. **Customize**: Select spice level, portion size, and add-ons
4. **Add to Cart**: Add items to your cart
5. **Checkout**: Review order and place it
6. **Track Order**: View real-time order status
7. **Rate & Review**: Provide feedback after dining

### For Admins

1. Navigate to `/admin`
2. Manage menu items (add, edit, delete)
3. View orders and analytics
4. Monitor customer reviews

## 📁 Project Structure

```
3d-restaurant-menu/
├── frontend/
│   ├── src/
│   │   ├── components/      # Reusable components
│   │   │   ├── FoodViewer3D.tsx
│   │   │   ├── MenuItemCard.tsx
│   │   │   ├── Cart.tsx
│   │   │   └── ...
│   │   ├── pages/           # Page components
│   │   │   ├── Home.tsx
│   │   │   ├── Menu.tsx
│   │   │   ├── Checkout.tsx
│   │   │   └── ...
│   │   ├── store/           # State management
│   │   │   ├── cartStore.ts
│   │   │   ├── menuStore.ts
│   │   │   └── ...
│   │   ├── types/           # TypeScript types
│   │   ├── data/            # Mock data
│   │   └── App.tsx
│   └── package.json
├── backend/
│   ├── routes/              # API routes
│   │   ├── menu.js
│   │   ├── orders.js
│   │   └── ...
│   └── server.js
└── README.md
```

## 🎯 Key Features Implementation

### 3D Viewer
The 3D viewer uses React Three Fiber for rendering. Each dish can have a custom 3D model (`.glb`/`.gltf` format). Currently, placeholder geometries are used, but you can replace them with actual 3D models.

### State Management
Zustand stores are used for:
- Cart management
- Menu filtering
- Order tracking
- Reviews

### Responsive Design
The app is fully responsive and optimized for tablet devices, which are ideal for restaurant tables.

## 🔄 API Endpoints

### Menu
- `GET /api/menu` - Get all menu items
- `GET /api/menu/:id` - Get single menu item

### Orders
- `POST /api/orders` - Create new order
- `GET /api/orders` - Get all orders
- `GET /api/orders/:id` - Get single order
- `PATCH /api/orders/:id/status` - Update order status

### Reviews
- `POST /api/reviews` - Create review
- `GET /api/reviews` - Get all reviews
- `GET /api/reviews/item/:itemId` - Get reviews for item
- `GET /api/reviews/order/:orderId` - Get reviews for order

### Admin
- `GET /api/admin/menu` - Get all menu items (admin)
- `POST /api/admin/menu` - Create menu item
- `PUT /api/admin/menu/:id` - Update menu item
- `DELETE /api/admin/menu/:id` - Delete menu item

## 🎨 Customization

### Adding 3D Models
1. Export your 3D models as `.glb` or `.gltf` format
2. Place them in `frontend/public/models/`
3. Update the `model3D` property in menu items
4. Use `useGLTF` hook in `FoodViewer3D.tsx` to load models

### Styling
The app uses Tailwind CSS. Customize colors in `tailwind.config.js`:
```js
colors: {
  primary: {
    // Your primary color palette
  }
}
```

## 📱 Device Compatibility

- **Primary**: Tablets (iPad, Android tablets)
- **Secondary**: Desktop browsers
- **Mobile**: Responsive but optimized for larger screens

## 🔒 Security Considerations

- Add authentication for admin panel
- Implement rate limiting for API
- Add input validation and sanitization
- Use HTTPS in production
- Implement proper CORS policies

## 🚧 Future Enhancements

- [ ] Gesture controls for 3D viewer
- [ ] Voice-based ordering
- [ ] AI-generated dish recommendations
- [ ] QR-scanner login
- [ ] Payment gateway integration
- [ ] Multi-language support
- [ ] Real-time order updates via WebSockets
- [ ] Database integration (MongoDB/PostgreSQL)
- [ ] Image upload for menu items
- [ ] Advanced analytics dashboard

## 📄 License

This project is open source and available under the MIT License.

## 👥 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📞 Support

For issues, questions, or contributions, please open an issue on the repository.

---

**Made with ❤️ for modern restaurants**


