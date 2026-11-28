# Apna Shopping Store

A complete, independent Indian general-purpose online shopping e-commerce application built from scratch with **Next.js (App Router)**, **TypeScript**, **Tailwind CSS**, **Supabase PostgreSQL / Auth / Storage**, **Razorpay**, and **WhatsApp** notifications.

## Key Features
- **Bilingual Storefront (English + Hindi)** with live header toggle (`EN | हिं`)
- **12 Categories & 108 Demo Products** across Electronics, Mobile Accessories, Fashion (Men & Women), Home & Kitchen, Home Decor, Beauty & Personal Care, Grocery & Daily Needs, Sports & Fitness, Toys & Games, Books & Stationery, and Tools & Accessories
- **21 Independent Storefront Pages**: Home, Shop All, Categories, Product Details, Search Results, Shopping Cart, Checkout, Order Success, Order Tracking, Login, Register, My Account, My Orders, Wishlist, About Us, Contact Us, FAQ, Privacy Policy, Terms & Conditions, Shipping Policy, Return & Refund Policy
- **Secure Admin Dashboard (`/admin`)**: Dashboard Analytics, Product CRUD + Image Upload, Category & Coupon Management, Order Management + Status Updates + Print Invoice + CSV Export, Customer Management, and Live Editable Website Settings
- **Payment Gateway**: Cash on Delivery, UPI, and **Razorpay** (Test/Live mode, server-side order creation, HMAC-SHA256 signature verification, and honest failure handling)
- **Database**: Full Supabase PostgreSQL schema (`supabase/migrations/001_initial_schema.sql` & `supabase/seed.sql`) with automatic server-side JSON persistence (`data/store-db.json`) when Supabase keys are not yet configured.

## Quick Start
```bash
npm install
npm run dev
```

Configure `.env.local` (see `.env.example`) to enable Supabase PostgreSQL/Auth/Storage, Razorpay Test/Live keys, and optional WhatsApp Business Cloud API.
