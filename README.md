glowaura-uae-01/
│
├── backend/
│   ├── server.js
│   ├── package.json
│   ├── .env (create manually)
│
├── frontend/
│   ├── pages/
│   │   ├── index.js
│   │   ├── shop.js
│   │   ├── cart.js
│   ├── components/
│   ├── package.json
│   ├── next.config.js
│
└── README.md
{
  "name": "glowaura-backend",
  "version": "1.0.0",
  "type": "module",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^4.19.2",
    "cors": "^2.8.5",
    "dotenv": "^16.4.5"
  }
}
import express from "express";
import cors from "cors";
import dotenv from "dotenv";

dotenv.config();

const app = express();
app.use(cors());
app.use(express.json());

// Dummy Products (Dropshipping Ready)
let products = [
  {
    id: 1,
    name: "Luxury Beauty Cream",
    price: 25,
    image: "https://via.placeholder.com/300"
  },
  {
    id: 2,
    name: "Fashion Designer Bag",
    price: 45,
    image: "https://via.placeholder.com/300"
  }
];

// Home route
app.get("/", (req, res) => {
  res.send("GLOWAURA UAE 01 API Running 🚀");
});

// Get products
app.get("/products", (req, res) => {
  res.json(products);
});

// Add product (Admin use)
app.post("/products", (req, res) => {
  const newProduct = { id: Date.now(), ...req.body };
  products.push(newProduct);
  res.json(newProduct);
});

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => console.log("Server running on", PORT));
PORT=5000
{
  "name": "glowaura-frontend",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  },
  "dependencies": {
    "next": "14.2.5",
    "react": "18.3.1",
    "react-dom": "18.3.1",
    "axios": "^1.6.8"
  }
}
const nextConfig = {
  reactStrictMode: true
};

module.exports = nextConfig;
import { useEffect, useState } from "react";
import axios from "axios";

export default function Home() {
  const [products, setProducts] = useState([]);

  useEffect(() => {
    axios.get("http://localhost:5000/products")
      .then(res => setProducts(res.data));
  }, []);

  return (
    <div style={{ fontFamily: "Arial", padding: 20 }}>
      
      {/* HEADER */}
      <h1 style={{ fontSize: 32 }}>GLOWAURA UAE 01</h1>
      <p>Luxury Beauty & Fashion Dropshipping Store 🇦🇪</p>

      {/* HERO */}
      <div style={{
        background: "#111",
        color: "white",
        padding: 30,
        borderRadius: 10,
        marginTop: 20
      }}>
        <h2>Glow Like Never Before ✨</h2>
        <button style={{ padding: 10, marginTop: 10 }}>
          Shop Now
        </button>
      </div>

      {/* PRODUCTS */}
      <h2 style={{ marginTop: 30 }}>Products</h2>

      <div style={{
        display: "grid",
        gridTemplateColumns: "repeat(2, 1fr)",
        gap: 15
      }}>
        {products.map(p => (
          <div key={p.id} style={{
            border: "1px solid #ddd",
            padding: 10,
            borderRadius: 10
          }}>
            <img src={p.image} width="100%" />
            <h3>{p.name}</h3>
            <p>${p.price}</p>
            <button>Add to Cart</button>
          </div>
        ))}
      </div>

    </div>
  );
}
import { useEffect, useState } from "react";
import axios from "axios";

export default function Shop() {
  const [products, setProducts] = useState([]);

  useEffect(() => {
    axios.get("http://localhost:5000/products")
      .then(res => setProducts(res.data));
  }, []);

  return (
    <div style={{ padding: 20 }}>
      <h1>Shop</h1>

      {products.map(p => (
        <div key={p.id} style={{ marginBottom: 20 }}>
          <h3>{p.name}</h3>
          <p>${p.price}</p>
        </div>
      ))}
    </div>
  );
}
export default function App({ Component, pageProps }) {
  return <Component {...pageProps} />
}
# GLOWAURA UAE 01 🚀

Luxury Beauty & Fashion Dropshipping Store

## Stack
- Next.js
- Express.js
- Free Deployment Ready

## Run Backend
cd backend
npm install
npm start

## Run Frontend
cd frontend
npm install
npm run dev

## Deploy
- Frontend: Vercel
- Backend: Render
node server.js