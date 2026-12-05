### Little Lemon Newsletter Sign-Up App

A React Native mobile app that lets users view a welcome screen, move to a newsletter sign-up screen, enter an email address with live validation, and see a confirmation alert when subscribing.

## Demo Preview

![Little Lemon Newsletter App Demo](./little_lemon.gif)

## How This App Was Built

1. **Set up the starter files:** Extracted the starter project files and opened them in VS Code to prepare the development environment.

2. **Configure the project and environment:** Reviewed and set up the project structure and dependencies so the app could run cleanly.

3. **Set up screen navigation:** Configured stack navigation in `navigators/RootNavigator.js` using React Navigation so users can move between screens.

4. **Build the Welcome screen:** Created the Welcome screen with `View`, `Text`, `Image`, and a `Pressable` **Newsletter** button that navigates to the Subscribe screen.

5. **Build the Subscribe screen:** Added a `TextInput` box for typing an email address, a **Subscribe** button, and an `Alert` pop-up to confirm subscription.

6. **Add email validation:** Connected the `validateEmail` helper utility so the **Subscribe** button turns on only when the email address is valid and stays disabled otherwise.

## Getting Started

1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the app with Expo:
   ```bash
   npx expo start
   ```
