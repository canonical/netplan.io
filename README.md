# netplan.io
[![Code coverage](https://codecov.io/gh/canonical-web-and-design/netplan.io/branch/main/graph/badge.svg)](https://codecov.io/gh/canonical-web-and-design/netplan.io)

This is the repo for the Netplan site

## Local development

### Using Task (Recommended)

The recommended way to run the site locally uses [Task](https://taskfile.dev/) for dependency management and task automation.

**Prerequisites:**
- [Task](https://taskfile.dev/installation/) installed

**Setup and run:**

```bash
# install Task
sudo snap install task --classic

# Start the development server with watch mode
task start
```

This will build the CSS/JS and start the Flask server at http://127.0.0.1:8024. Changes to Sass/JS files will automatically rebuild.

**Useful tasks:**
- `task build` - Build CSS and JavaScript assets
- `task watch` - Watch for file changes and rebuild assets (run in separate terminal)
- `task serve` - Run the Flask server only
- `task test` - Run all tests
- `task lint` - Run linters (Python, JS, SCSS)
- `task format` - Format Python code
- `task clean` - Remove build artifacts and dependencies
- `task clean-all` - Complete environment reset

### Using Workshop (Alternative)

**Prerequisites:**
- [Workshop](https://ubuntu.com/workshop/docs/) installed, with LXD 6.8 or newer

```bash
# install Workshop
sudo snap install --classic workshop

# first-time setup
workshop launch

# Start the development server with watch mode
workshop run -- start
```

This builds the CSS/JS, starts the Flask server at http://127.0.0.1:8024, and forwards that port to your machine. Stop the server with `Ctrl+C`.

**Useful actions:**
- `workshop run -- build` - Build CSS and JavaScript assets
- `workshop run -- test` - Build assets, run the linters and the Python tests
- `workshop run -- yarn <script>` - Run an individual Yarn script

# Deploy
You can find the deployment config in the deploy folder.
