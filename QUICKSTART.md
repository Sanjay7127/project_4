# 🚀 Quick Start Guide

## Installation

### 1. Frontend Setup

```bash
cd frontend
npm install --legacy-peer-deps
npm run dev
```

The frontend will be running at `http://localhost:5173`

### 2. Backend Setup (Optional)

```bash
cd backend
npm install
npm start
```

The backend will be running at `http://localhost:3000`

Note: The app works with mock data even without the backend running.

## First Steps

1. **Open the app**: Navigate to `http://localhost:5173`
2. **Browse menu**: Click "Browse Menu" to see available dishes
3. **View 3D**: Click "View 3D" on any dish to see the 3D viewer
4. **Add to cart**: Customize and add items to your cart
5. **Place order**: Go to checkout and place an order
6. **View admin**: Navigate to `/admin` to see the admin panel

## Features to Try

### 3D Viewer
- Click "View 3D" on any menu item
- Use mouse/touch to:
  - Rotate: Click and drag
  - Zoom: Scroll or pinch
  - Pan: Right-click and drag (or two-finger drag on touch)

### Customization
- Add items to cart
- Customize spice level, portion size, and add-ons
- Add special instructions

### Order Tracking
- Place an order
- Watch the order status update in real-time
- Rate and review after completion

### Admin Panel
- Navigate to `/admin`
- View statistics
- Manage menu items
- View orders and reviews

## Adding 3D Models

To add actual 3D models to dishes:

1. Export your 3D model as `.glb` or `.gltf` format
2. Place it in `frontend/public/models/`
3. Update the menu item in `frontend/src/data/mockMenu.ts`:
   ```typescript
   {
     id: '1',
     name: 'My Dish',
     model3D: '/models/my-dish.glb',
     // ... other properties
   }
   ```
4. Update `FoodViewer3D.tsx` to load the model:
   ```typescript
   import { useGLTF } from '@react-three/drei';
   
   function FoodModel({ item }: { item: MenuItem }) {
     const { scene } = useGLTF(item.model3D || '/models/default.glb');
     return <primitive object={scene} />;
   }
   ```

## Troubleshooting

### Port already in use
If port 5173 is in use, Vite will automatically use the next available port.

### 3D models not loading
- Ensure models are in `.glb` or `.gltf` format
- Check the path is correct (relative to `public/` folder)
- Check browser console for errors

### Dependencies issues
If you encounter dependency conflicts:
```bash
npm install --legacy-peer-deps
```

## Next Steps

- Customize colors in `tailwind.config.js`
- Add your own menu items
- Connect to a real database
- Deploy to production


