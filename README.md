# Todo App

A beautiful, modern cross-platform Todo application built with Expo, React Native, and Convex. Organize your tasks, track your progress, and enjoy a delightful user experience with light/dark themes, cloud sync, and more.

## ✨ Features

- 📝 Add, edit, complete, and delete todos
- 📊 Progress stats and visual feedback
- 🌗 Light & dark mode with instant switching
- ☁️ Cloud sync powered by [Convex](https://convex.dev/)
- 🎨 Custom gradients and smooth UI
- ⚡ Fast, responsive, and mobile-first
- 🔒 Reset all todos (Danger Zone)
- 🔔 Preferences for notifications and auto-sync

## 📦 Tech Stack

- [Expo](https://expo.dev/) + [React Native](https://reactnative.dev/)
- [Convex](https://convex.dev/) for backend and real-time sync
- [expo-router](https://expo.github.io/router/) for navigation
- [@expo/vector-icons](https://docs.expo.dev/guides/icons/) for icons
- [LinearGradient](https://docs.expo.dev/versions/latest/sdk/linear-gradient/) for gradients
- TypeScript for type safety

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) >= 18
- [Expo CLI](https://docs.expo.dev/get-started/installation/)
- [Convex CLI](https://docs.convex.dev/cli/installation)

### Installation

1. **Clone the repo**
   ```sh
   git clone https://github.com/your-username/todo-app.git
   cd todo-app
   ```

2. **Install dependencies**
   ```sh
   npm install
   ```

3. **Set up Convex**
   - Create a [Convex project](https://docs.convex.dev/get-started/quickstart).
   - Copy your Convex deployment URL to `.env.local`:
     ```
     EXPO_PUBLIC_CONVEX_URL="https://<your-convex-url>"
     ```

4. **Start the development server**
   ```sh
   npx expo start
   ```

## 🛠️ Scripts

- `npm run start` — Start Expo dev server
- `npm run android` — Run on Android device/emulator
- `npm run ios` — Run on iOS simulator
- `npm run web` — Run in browser
- `npm run lint` — Lint code
- `npm run reset-project` — Reset project to blank state (see [`scripts/reset-project.js`](scripts/reset-project.js))

## 📁 Project Structure

```
app/                # App screens and navigation
components/         # Reusable UI components
assets/             # Fonts, images, styles
constants/          # App-wide constants
hooks/              # Custom React hooks
convex/             # Convex backend functions & schema
scripts/            # Utility scripts
```

## 🧑‍💻 Contributing

1. Fork the repo
2. Create your feature branch (`git checkout -b feature/my-feature`)
3. Commit your changes (`git commit -am 'Add feature'`)
4. Push to the branch (`git push origin feature/my-feature`)
5. Open a Pull Request

## 📄 License

MIT

---

Made with ❤️ using [Expo](https://expo.dev/)