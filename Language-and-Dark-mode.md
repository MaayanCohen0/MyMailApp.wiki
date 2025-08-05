# 🌐 Languages & Dark Mode Support

## 🗣️ Multilingual Support
Our app supports multiple languages to ensure a seamless and accessible experience for users worldwide.

### ✅ Android Supported Languages
- 🇬🇧 **English** (default)
- 🇩🇪 **German**
- 🇫🇷 **French**

All interface elements, including buttons, labels, system messages, and error prompts, adapt dynamically based on the selected language.

### 🏗️ Language Adaptation Details
- The app uses the device's **system language settings** to determine which translation file to use
- If the chosen language is unsupported, the app defaults to **English**
- **All strings are localized** via `.xml` resource files on Android and `.json`/`.arb` (or similar) on Web, with keys like:

```xml
<string name="login_button">Login</string> <!-- English -->
<string name="login_button">Connexion</string> <!-- French -->
<string name="login_button">Anmelden</string> <!-- German -->
```

- Even **date formats**, **placeholders**, and **error messages** are localized

## 🌙 Dark Mode Support
The application supports **light** and **dark** modes to enhance visual comfort and accessibility.

### 🌗 How It Works
- Follows the device's **system appearance setting** (Android & Web)
- Can be manually overridden (planned feature)

### 🎨 UI Adaptations
- Backgrounds, text, icons, and borders adjust dynamically
- Ensures proper contrast and readability in both themes

**Examples:**

| Element | Light Mode | Dark Mode |
|---------|------------|-----------|
| Mail Background (Read) | `#F0F0F0` | `#1A1A1A` |
| Mail Background (Unread) | `#FFF9C4` (light yellow) | `#665500` (dark gold) |
| Text | `#000000` | `#FFFFFF` |
| Icons | Dark Gray | Light Gray |


# 📸 Screenshots

## Dark vs. Light mode views - click the dark / light mode toggle on top
### Web 
<p float="left">
  <img src="https://github.com/user-attachments/assets/e08e78f8-6096-4759-b938-289712a3986f" alt="Screenshot 1" width="1000"/>
  <img src="https://github.com/user-attachments/assets/0fe66c8b-a427-4e6d-8be8-fc69fbd78423" alt="Screenshot 1" width="1000"/>
</p>

### Android
<p float="left">
  <img src="https://github.com/user-attachments/assets/867da4e0-0447-466b-bfa3-e9cfa158b5b3" alt="Screenshot 1" width="300"/>
  <img src="https://github.com/user-attachments/assets/2a1b2448-e061-4980-abf6-2820ea454ecc" alt="Screenshot 1" width="300"/>
</p>


## English, German and French interface examples
<p float="left">
  <img src="https://github.com/user-attachments/assets/def7807e-47c4-41aa-97a4-0c8a6e4344bf" alt="Screenshot 1" width="300"/>
  <img src="https://github.com/user-attachments/assets/915da575-503c-409e-830d-eb35d63b861e" alt="Screenshot 1" width="300"/>
</p>

<p float="left">
  <img src="https://github.com/user-attachments/assets/76d9832c-da51-467d-9d78-f9ae56f002b6" alt="Screenshot 1" width="300"/>
  <img src="https://github.com/user-attachments/assets/aa46ee9e-8e76-43eb-9dc0-1e5a88efa937" alt="Screenshot 1" width="300"/>
</p>

<p float="left">
  <img src="https://github.com/user-attachments/assets/08734308-1d8f-4aa8-9cf9-288ab4fdabf7" alt="Screenshot 1" width="300"/>
  <img src="https://github.com/user-attachments/assets/d73c56e4-fa40-4ab1-a0c6-6f64c413196b" alt="Screenshot 1" width="300"/>
</p>
