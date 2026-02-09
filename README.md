# OneHand - Crowdfunding Platform

> A modern, full-stack crowdfunding platform that connects creators with backers to bring innovative projects to life.

![OneHand Banner](./docs/images/banner.png)

[![Frontend](https://img.shields.io/badge/Frontend-Remix%20%7C%20React-blue)](https://github.com/OneHand-project/onehand_front)
[![Backend](https://img.shields.io/badge/Backend-Spring%20Boot%20%7C%20Java-green)](https://github.com/OneHand-project/OneHand_backend)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 📋 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Screenshots](#-screenshots)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Repositories](#-repositories)
- [Getting Started](#-getting-started)
- [Project Structure](#-project-structure)
- [Contributing](#-contributing)

## 🎯 Overview

**OneHand** is a comprehensive crowdfunding platform designed to democratize fundraising for creative projects, startups, and social causes. The platform provides an intuitive interface for campaign creators to showcase their ideas and for backers to discover and support projects they believe in.

### Why OneHand?

- **Creator-Focused**: Powerful tools for campaign management with rich text editing and media support
- **User-Friendly**: Intuitive interface with advanced search and filtering capabilities
- **Secure**: JWT-based authentication and role-based access control
- **Scalable**: Built with modern technologies for high performance and reliability
- **Feature-Rich**: Ratings, wishlists, email notifications, and real-time analytics

## ✨ Key Features

### For Campaign Creators
- 📝 **Rich Campaign Editor** - Create compelling campaigns with TipTap rich text editor
- 📊 **Analytics Dashboard** - Track campaign performance, backers, and funding progress
- 🖼️ **Media Management** - Upload and manage campaign images with AWS S3 integration
- 📧 **Email Notifications** - Automated updates to backers and supporters
- 🎯 **Category Organization** - Organize campaigns across multiple categories

### For Backers
- 🔍 **Advanced Search** - Find campaigns by category, status, or keywords
- ⭐ **Rating System** - Review and rate campaigns to help others discover quality projects
- 💝 **Wishlist** - Save favorite campaigns for later
- 📱 **Responsive Design** - Seamless experience across all devices
- 🎨 **Modern UI** - Beautiful interface with Tailwind CSS and Radix UI components

### Platform Features
- 🔐 **Secure Authentication** - JWT-based auth with email verification
- 👥 **Role-Based Access** - User and admin roles with proper authorization
- 💳 **Progress Tracking** - Visual campaign progress with goal tracking
- 📈 **Real-time Updates** - Live campaign statistics and ratings
- 🌐 **RESTful API** - Well-documented API for easy integration

## 📸 Screenshots

### Homepage
![Homepage](./docs/images/homepage.png)
*Discover trending campaigns and featured projects*

### Campaign Details
![Campaign Page](./docs/images/campaign-details.png)
*Detailed campaign view with rich content and progress tracking*

### Campaign Creation
![Create Campaign](./docs/images/create-campaign.png)
*Intuitive campaign creation with rich text editor*

### User Dashboard
![Dashboard](./docs/images/dashboard.png)
*Manage your campaigns and track performance*

### Mobile Experience
<p align="center">
  <img src="./docs/images/mobile-1.png" width="30%" />
  <img src="./docs/images/mobile-2.png" width="30%" />
  <img src="./docs/images/mobile-3.png" width="30%" />
</p>

*Fully responsive design for mobile devices*

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Client Layer                             │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │          Remix Frontend (React + TypeScript)              │  │
│  │  • Server-Side Rendering  • Rich UI Components            │  │
│  │  • TipTap Editor          • Radix UI + Tailwind CSS       │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              ↓ ↑
                         HTTPS / REST API
                              ↓ ↑
┌─────────────────────────────────────────────────────────────────┐
│                      Application Layer                           │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │        Spring Boot Backend (Java 17)                      │  │
│  │                                                            │  │
│  │  ┌────────────┐  ┌─────────────┐  ┌──────────────┐      │  │
│  │  │ Controllers│→ │  Services   │→ │ Repositories │      │  │
│  │  └────────────┘  └─────────────┘  └──────────────┘      │  │
│  │                                                            │  │
│  │  • JWT Auth        • Campaign Mgmt    • Rating System    │  │
│  │  • User Mgmt       • File Upload      • Wishlist         │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              ↓ ↑
                         JPA / Hibernate
                              ↓ ↑
┌─────────────────────────────────────────────────────────────────┐
│                        Data Layer                                │
│  ┌──────────────────┐              ┌──────────────────┐         │
│  │   PostgreSQL     │              │    AWS S3        │         │
│  │  • User Data     │              │  • Campaign Imgs │         │
│  │  • Campaigns     │              │  • User Avatars  │         │
│  │  • Ratings       │              │  • Media Files   │         │
│  └──────────────────┘              └──────────────────┘         │
└─────────────────────────────────────────────────────────────────┘

External Services:
├── Email Service (SMTP) - User notifications & verification
└── AWS S3 - Secure file storage and CDN
```

## 🛠️ Tech Stack

### Frontend
| Technology | Purpose |
|------------|---------|
| **Remix** | Full-stack React framework with SSR |
| **React 18** | UI library for building components |
| **TypeScript** | Type-safe JavaScript |
| **Tailwind CSS** | Utility-first CSS framework |
| **Radix UI** | Accessible component primitives |
| **TipTap** | Rich text editor |
| **Recharts** | Data visualization |
| **Vite** | Fast build tool |

### Backend
| Technology | Purpose |
|------------|---------|
| **Spring Boot** | Enterprise Java framework |
| **Spring Security** | Authentication & authorization |
| **Spring Data JPA** | Database access layer |
| **PostgreSQL** | Relational database |
| **AWS S3** | Cloud file storage |
| **Maven** | Dependency management |
| **Lombok** | Reduce boilerplate code |

## 📦 Repositories

This repository contains **documentation only**. Each component has its own repository:

| Repository | Description | Tech Stack | Documentation |
|------------|-------------|------------|---------------|
| [**onehand_front**](https://github.com/OneHand-project/onehand_front) | Frontend application with rich UI | Remix, React, TypeScript, Tailwind | [Frontend Docs](frontend/README.md) |
| [**OneHand_backend**](https://github.com/OneHand-project/OneHand_backend) | RESTful API backend | Spring Boot, Java 17, PostgreSQL | [Backend Docs](backend/README.md) |

## 🚀 Getting Started

This is a documentation repository using git submodules. To work with the actual code:

### Quick Start

```bash
# Clone with all submodules
git clone --recurse-submodules https://github.com/OneHand-project/OneHand.git
cd OneHand

# Frontend setup
cd frontend
npm install
npm run dev

# Backend setup (in new terminal)
cd backend
./mvnw spring-boot:run
```

### Prerequisites

**Frontend:**
- Node.js >= 20.0.0
- npm or bun

**Backend:**
- Java JDK 17+
- PostgreSQL 12+
- Maven 3.6+
- AWS Account (for S3)

### Detailed Setup

For detailed setup instructions, see:
- 📘 [Frontend Setup Guide](frontend/README.md)
- 📗 [Backend Setup Guide](backend/README.md)

## 📁 Project Structure

```
OneHand/
├── docs/
│   └── images/              # Screenshots and diagrams
├── frontend/                # Frontend submodule
│   ├── app/
│   │   ├── components/      # Reusable UI components
│   │   ├── routes/          # Remix routes (pages)
│   │   ├── hooks/           # Custom React hooks
│   │   ├── lib/             # Utility libraries
│   │   └── utils/           # Helper functions
│   ├── public/              # Static assets
│   └── README.md            # Frontend documentation
├── backend/                 # Backend submodule
│   └── src/
│       └── main/
│           ├── java/
│           │   └── com/example/demo/
│           │       ├── controller/    # REST endpoints
│           │       ├── service/       # Business logic
│           │       ├── repository/    # Data access
│           │       ├── entity/        # JPA entities
│           │       ├── dto/           # Data transfer objects
│           │       └── config/        # Configuration
│           └── resources/
│  🤝 Contributing

We welcome contributions! Here's how you can help:

1. **Fork** the frontend or backend repository
2. **Create** a feature branch (`git checkout -b feature/AmazingFeature`)
3. **Commit** your changes (`git commit -m 'Add some AmazingFeature'`)
4. **Push** to the branch (`git push origin feature/AmazingFeature`)
5. **Open** a Pull Request

### Development Guidelines

- Follow existing code style and conventions
- Write meaningful commit messages
- Add tests for new features
- Update documentation as needed
- Ensure all tests pass before submitting PR

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👥 Team

Built with ❤️ by the OneHand team

## 📞 Contact

- **Project Link**: [https://github.com/OneHand-project/OneHand](https://github.com/OneHand-project/OneHand)
- **Frontend Repo**: [https://github.com/OneHand-project/onehand_front](https://github.com/OneHand-project/onehand_front)
- **Backend Repo**: [https://github.com/OneHand-project/OneHand_backend](https://github.com/OneHand-project/OneHand_backend)

---

<p align="center">
  <sub>Made with 🚀 by OneHand Team</sub>
</p>
**Work on a submodule:**
```bash
cd frontend  # or backend
git checkout -b feature/my-feature
# Make changes...
git commit -m "Add feature"
git push origin feature/my-feature
```

## 🎨 Design Philosophy

- **User-Centric**: Every feature designed with user experience in mind
- **Accessibility**: WCAG-compliant components for inclusive design
- **Performance**: Optimized loading with SSR and efficient data fetching
- **Security**: Industry-standard security practices and encryption
- **Scalability**: Microservices-ready architecture

## Contributing

1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

See individual submodule repositories for license information.
