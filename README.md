# Localleaf

Localleaf is a local alternative to [Overleaf](https://www.overleaf.com), designed to provide a lightweight, platform-independent LaTeX development environment while minimizing system pollution. Collaboration is enabled through [VS Code](https://code.visualstudio.com).

<img src="assets/screenshot.png" alt="A screenshot of a project being edited in Localleaf">
<p align="center">
  Figure 1: A screenshot of a project being edited in Localleaf.
</p>

## Features

- **Platform-independent:** Runs inside [Podman](https://podman.io) containers to avoid polluting the host system.
- **Containerized LaTeX environment:** Easy to build and manage LaTeX environments with minimal setup.
- **VS Code integration:** Designed for use within VS Code for a seamless LaTeX development experience. Use the [LaTeX Workshop](https://github.com/James-Yu/LaTeX-Workshop) extension for editing compilation, and the [Live Share](https://github.com/microsoft/live-share) for real-time collaborative development.

## Prerequisites

- **Podman:** Required for container management. Make sure [Podman](https://podman.io/docs/installation) is installed on your system.
- **VS Code:** Recommended for development and collaboration.

## Installation & Setup

1. Build the LaTeX environment
    Run the following script to compile the containerized LaTeX environment:
    ```bash
    bash scripts/build.sh
    ```
2. Open the project in VS Code
    Install the LaTeX Workshop extension to enable LaTeX editing and compilation features.
3. Optional: Format LaTeX code
    If you need to format your LaTeX files, [tex-fmt](https://github.com/WGUNDERWOOD/tex-fmt) is recommended.

## Usage
- Use VS Code to edit LaTeX files as usual.
- Compile and preview documents directly inside VS Code.
- Collaborate in real-time using VS Code's remote development features.

## Contributing

Contributions are welcome! Please fork the repository, make your changes, and submit a pull request.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
