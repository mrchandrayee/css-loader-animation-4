# CSS Loader Animation — Complete Runnable Project

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=for-the-badge&logo=github)](https://mrchandrayee.github.io/css-loader-animation-4/)
[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org) [![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)

Recreated from the supplied 25.03-second screen recording titled **CSS LOADER ANIMATION**.

## Loaders visible in the video

The recording shows eight loader examples:

1. Flip Cube
2. Conic Gradient Spinner
3. Double Ring
4. Ripple
5. Hourglass
6. Ping Pong
7. Diamond Orbit
8. Typing Dots

## CSS snippets transcribed from the visible screen

### 1. Flip Cube
```css
.flip-cube {
  animation: flipCube 1.5s infinite ease-in-out;
}
```

### 2. Conic Gradient Spinner
```css
.conic-spinner {
  background: conic-gradient(...);
  animation: spin 1s linear infinite;
}
```

### 3. Double Ring
```css
.double-ring {
  border-top-color: #38bdf8;
  border-bottom-color: #f472b6;
  animation: spin 1s linear infinite;
}
```

### 4. Ripple
```css
.ripple span {
  border: 4px solid #60a5fa;
  animation: ripple 1.8s infinite;
}
```

### 5. Hourglass
```css
.hourglass::before,
.hourglass::after {
  animation: 1.6s infinite ease-in-out;
}
```

### 6. Ping Pong
```css
.pingpong::before,
.pingpong::after {
  animation: 1s ease-in-out infinite alternate;
}
```

### 7. Diamond Orbit
```css
.diamond-orbit {
  animation: spin 2s linear infinite;
}
```

### 8. Typing Dots
```css
.typing span {
  animation: type .9s infinite ease-in-out;
}
```

## Implemented features

- Eight separate loader previews
- Matching labels and visible CSS snippets
- Dark navy card layout with orange outer border
- CSS-only keyframe animations
- Responsive single-column mobile layout
- No external libraries or image assets

## Run

Extract the ZIP and open `index.html` in any modern browser. No npm installation, build step, or internet connection is required.

## Project files

- `index.html` — all eight loader previews and code panels
- `style.css` — complete styling and keyframe animations
- `script.js` — intentionally minimal; animation is handled by CSS
- `README.md` — extracted snippets and run guide

## Source fidelity

The eight loader names and CSS declarations above are transcribed from the visible code panels in the recording. The video does not show every supporting selector or full `@keyframes` definition, so those missing implementation details have been reconstructed to make each loader run. The project reproduces the visible examples and their motion, but is not claimed to be a byte-for-byte recovery of the original source.

## 👨‍💻 Author

**mrchandrayee** · [GitHub](https://github.com/mrchandrayee)

## 📄 License

[MIT License](./LICENSE)
