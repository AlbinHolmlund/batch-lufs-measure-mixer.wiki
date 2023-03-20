# Batch LUFS Measure & Mixer Tool

Welcome to the Batch LUFS Measure & Mixer Tool GitHub wiki! This tool is designed to measure the loudness of audio files using the LUFS (Loudness Units relative to Full Scale) standard and mix multiple audio files together. This wiki provides an overview of the project structure and its key components.

## Table of Contents

- [Project Structure](#project-structure)
- [Installation and Usage](#installation-and-usage)
- [Dependencies](#dependencies)

## Project Structure

```lua
.
├── README.md
├── build
│   ├── ...
├── dist
│   ├── ...
├── package-lock.json
├── package.json
├── public
│   ├── ...
├── src
│   ├── App.css
│   ├── App.js
│   ├── App.test.js
│   ├── AudioFilePicker.js
│   ├── AudioMixer.js
│   ├── AudioMixer.old.js
│   ├── FileCache.js
│   ├── helpers.js
│   ├── index.css
│   ├── index.js
│   ├── logo.svg
│   ├── reportWebVitals.js
│   ├── setupTests.js
│   ├── translations.json
│   └── useLanguage.js
├── yarn-error.log
└── yarn.lock
```

-   `README.md`: The main documentation file.
-   `build`: Contains compiled production-ready files.
-   `dist`: Contains the executable files for different platforms (Windows, Mac, Linux).
-   `package-lock.json`: Automatically generated file with a complete dependency tree.
-   `package.json`: Contains metadata and dependencies for the project.
-   `public`: Contains static files that are served to the client.
-   `src`: Contains the main source code for the application.

## Installation and Usage

1.  Clone the repository to your local machine.
2.  Run `npm install` to install all required dependencies.
3.  To start the development server, run `npm run start`.
4.  To build the project for production, run `npm run build`.
5.  To package the application for different platforms (Windows, Mac, Linux), run `npm run electron-build`.

## Dependencies

-   [React](https://reactjs.org/) and [ReactDOM](https://reactjs.org/docs/react-dom.html): For building the user interface.
-   [@mui/material](https://mui.com/): Material-UI components for React.
-   [@emotion/react](https://emotion.sh/docs/@emotion/react) and [@emotion/styled](https://emotion.sh/docs/styled): CSS-in-JS library for styling components.
-   [electron](https://www.electronjs.org/): For building cross-platform desktop applications with JavaScript, HTML, and CSS.
-   [audiobuffer-to-wav](https://github.com/Jam3/audiobuffer-to-wav): For converting audio buffers to WAV format.
-   [file-saver](https://github.com/eligrey/FileSaver.js/): For client-side file saving.
-   [jszip](https://stuk.github.io/jszip/): For creating, reading, and editing .zip files.
-   [moment](https://momentjs.com/): For parsing, validating, manipulating, and displaying dates and times in JavaScript.
-   [express](https://expressjs.com/): For serving static files and handling API requests.
-   [fs-extra](https://github.com/jprichardson/node-fs-extra): For file system operations with extra methods.
-   [get-port](https://github.com/sindresorhus/get-port): For getting an available port.
-   [dotenv](https://github.com/motdotla/dotenv): For loading environment variables from .env files.