# 🛡️ SHEild AI

### AI-Powered Women Safety Platform

**Safer Journeys. Faster Alerts. Smarter Support.**

![AI Powered](https://img.shields.io/badge/AI-Powered-8A2BE2?style=for-the-badge&logo=google&logoColor=white)
![Women's Safety](https://img.shields.io/badge/Women's-Safety-EC4899?style=for-the-badge)
![Node.js](https://img.shields.io/badge/Node.js-22-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)

---

## ✨ Overview

Personal safety can depend on having the right information and support at the right moment.

**SHEild AI** is an AI-powered women's safety platform designed to support safer travel and quicker access to help.

It brings together smart safe-route guidance, SOS alerts, trusted guardians, an AI emergency assistant, evidence storage, and safety insights in one platform.

> **Our Vision:** To use artificial intelligence and modern technology to create a safer and more supportive environment for women.

---

## 🚀 Key Features

| Feature | Description |
|---|---|
| 🗺️ Smart Safe Route | Map-based route experience designed to help users consider safety while planning journeys. |
| 🚨 SOS Alerts | Emergency alert functionality to help users notify their support network. |
| 👥 Guardian Network | Connects users with trusted contacts for additional support. |
| 🤖 AI Emergency Assistant | AI-assisted guidance for emergency-related questions. |
| 🔐 Evidence Vault | Dedicated space for storing important evidence and records. |
| 📊 Safety Analytics | Safety-focused information and insights. |
| ⚠️ Real-time Risk Prediction | Location-related safety indicators to improve risk awareness. |

*Feature availability depends on the current implementation and configured services.*

---

## 🧰 Tech Stack

### Technologies Used

![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Google Maps](https://img.shields.io/badge/Google_Maps-4285F4?style=flat-square&logo=googlemaps&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

- **Frontend:** React 18, TypeScript
- **Application Framework:** React Router / Remix
- **Build Tool:** Vite
- **UI:** Chakra UI, Tailwind CSS, Emotion
- **Maps:** Google Maps API
- **AI Integration:** Google Gemini API
- **Database:** Neon Serverless
- **Authentication:** Auth.js ecosystem
- **Runtime:** Node.js 22

---

## 📁 Project Structure

```text
SHEild-AI-Women-Safety/
│
├── app/                  # Application source
├── apps/
│   └── web/              # Web application
├── scripts/              # Project scripts
│
├── .env.example          # Environment configuration
├── package.json          # Dependencies and scripts
├── react-router.config.ts
└── vercel.json           # Deployment configuration
```

---

## ⚙️ Installation & Setup

Follow these steps to run SHEild AI locally.

### Prerequisites

- Node.js 22
- npm
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Yash4774/SHEild-AI-Women-Safety.git
```

### 2. Navigate to the Project

```bash
cd SHEild-AI-Women-Safety
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the project root and configure the required API keys.

```env
GEMINI_API_KEY=

NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=

NEXT_PUBLIC_GOOGLE_CLIENT_ID=

DATABASE_URL=

AUTH_SECRET=
```

Add the appropriate credentials from the respective service providers.

**Important:** Never upload your `.env` file or expose private API credentials on GitHub.

### 5. Run the Development Server

```bash
npm --prefix apps/web run dev
```

Open the local URL displayed in your terminal.

### 6. Build for Production

```bash
npm run build
```

---

## 🔑 Environment Variables

| Variable | Purpose |
|---|---|
| `GEMINI_API_KEY` | Connects the AI assistant to Google Gemini. |
| `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY` | Enables Google Maps integration. |
| `NEXT_PUBLIC_GOOGLE_CLIENT_ID` | Supports Google authentication. |
| `DATABASE_URL` | Database connection configuration. |
| `AUTH_SECRET` | Authentication security configuration. |

Some variables may be optional depending on the features being used.

---

## 🌐 Deployment

The repository includes Vercel deployment configuration.

To deploy:

1. Push your code to GitHub.
2. Import the repository into Vercel.
3. Configure the required environment variables.
4. Select Node.js 22.
5. Build and deploy the application.

Ensure that all required external services and API credentials are configured before deployment.

---

## 🔒 Privacy & Safety

SHEild AI is designed with personal safety in mind.

- Protect sensitive user information.
- Keep API credentials secure.
- Avoid unnecessary collection of personal data.
- Treat AI-generated responses as guidance rather than guaranteed facts.
- Test emergency workflows carefully before relying on them.
- Make location-sharing permissions transparent to users.

**Disclaimer:** SHEild AI is a digital support platform and does not replace emergency services. In an emergency, contact the appropriate local authorities.

---

## 🤝 Contributing

Contributions and suggestions are welcome!

To contribute:

1. Fork this repository.
2. Create a new branch.

```bash
git checkout -b feature/your-feature
```

3. Commit your changes.

```bash
git commit -m "Add: your feature"
```

4. Push your branch.
5. Open a Pull Request.

---

## 📄 License

No license has been specified yet. A LICENSE file can be added to define the terms under which this project may be used and distributed.

---

## 👨‍💻 Author

**Yash4774**

- GitHub: [@Yash4774](https://github.com/Yash4774)
- Repository: [SHEild AI – Women Safety](https://github.com/Yash4774/SHEild-AI-Women-Safety)

---

### 💜 Building Technology for Safer Journeys.

**Empowering women through Artificial Intelligence and Innovation.**

⭐ If you like this project, consider giving the repository a star!
