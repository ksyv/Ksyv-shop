🏗️ Architecture du Projet ksyv

Ce document définit la structure modulaire pour le passage en production du Workshop ksyv.

🛠️ Stack Technique

Frontend : React 18+ (avec Vite.js pour la rapidité au dev).

Langage : TypeScript (Indispensable pour la sécurité des données de commande).

Styling : Tailwind CSS + Framer Motion (pour les animations fluides).

Backend/DB : Firebase Suite (Firestore pour les datas, Auth pour les users, Storage pour les STL).

Paiement : Stripe (via Firebase Cloud Functions pour la sécurité).

📂 Structure des Dossiers (src/)

src/
├── assets/             # Images (Logos, Icons), Polices, Vidéos
├── components/         # Composants réutilisables
│   ├── ui/             # Éléments atomiques (Boutons, Inputs, Badges)
│   ├── layout/         # Header, Footer, Sidebar (Admin)
│   └── shop/           # ProductCard, CartItem, Configurator
├── context/            # Contextes React (AuthContext, CartContext, AdminContext)
├── hooks/              # Custom Hooks (useFirestore, useStripe, useOrders)
├── pages/              # Vues principales (Home, Shop, Custom, Admin, Profile)
├── services/           # Configuration et API (firebase.ts, stripe.ts, analytics.ts)
├── styles/             # Global CSS et Tailwind Directives
├── types/              # Interfaces TypeScript (Product, Order, User, Stock)
└── utils/              # Fonctions utilitaires (formatage prix, calculs 3D)


🔐 Sécurité & Scalabilité

Variables d'environnement : Utilisation d'un fichier .env pour les clés API Firebase/Stripe.

Firebase Rules : Définition de règles Firestore strictes (seul l'admin écrit dans products, l'utilisateur ne lit que ses propres orders).

TypeScript : Typage fort pour éviter les erreurs sur les poids de filament ou les prix de peinture.

Cloud Functions : Les calculs de prix critiques et la création de sessions Stripe se feront côté serveur pour éviter la manipulation côté client.

🚀 Workflow Git

main : Branche de production (déploiement automatique via Vercel ou Firebase Hosting).

develop : Branche de staging.

feature/nom-de-la-feature : Pour chaque nouveau développement (ex: feature/stripe-integration).

📈 SEO & Meta

Utilisation de react-helmet-async pour des balises dynamiques sur chaque fiche produit.

Sitemap généré automatiquement pour Google Search Console.
