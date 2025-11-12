# Browser Automation MCP Server

Complete browser automation MCP server with full Playwright compatibility. Provides 25+ tools for comprehensive web automation, testing, and scraping.

## ✨ Features

- **25 Powerful Tools** - Complete browser automation suite
- **Real-time Control** - Visible browser with persistent sessions
- **Cross-platform** - Windows, Mac, and Linux support
- **MCP Integration** - Seamless AI assistant integration
- **Full Playwright Compatibility** - All major automation features

## 🛠️ Available Tools

### Core Navigation & Interaction
- `navigate_to_url` - Navigate to any website
- `click_element` - Click buttons and links by selector or text
- `fill_form` - Fill input fields
- `hover_element` - Hover over elements
- `drag_element` - Drag and drop elements
- `press_key` - Simulate keyboard input
- `select_option` - Select dropdown options

### Content & Data Extraction
- `get_page_content` - Get full HTML content
- `get_page_title` - Get current page title
- `get_element_text` - Extract text from specific elements
- `take_screenshot` - Capture page screenshots
- `take_snapshot` - Save full page HTML

### Advanced Features
- `evaluate_script` - Execute JavaScript in browser context
- `upload_file` - Handle file uploads
- `handle_dialog` - Manage browser dialogs (alerts, confirms, prompts)
- `wait_for_element` - Wait for elements to load
- `navigate_back` - Browser history navigation

### Monitoring & Verification
- `get_console_messages` - Monitor browser console logs
- `get_network_requests` - Track network requests/responses
- `verify_element_visible` - Check element visibility
- `verify_text_content` - Verify text content
- `setup_page` - Configure viewport and user agent

## 🚀 Quick Start

### Prerequisites

- **Node.js** 16.0.0 or higher
- **VS Code** or **Cursor** with Cline extension
- **Git** (optional, for cloning)

### One-Command Installation

#### Option 1: Install from npm (Recommended)

```bash
# Install globally
npm install -g browser-automation-mcp

# Run setup (automatically configures MCP)
browser-automation-mcp-setup
```

#### Option 2: Manual Installation

```bash
# Clone or download the repository
git clone https://github.com/nagappanm/browser-automation-mcp.git
cd browser-automation-mcp

# Install dependencies
npm install

# Build the server
npm run build

# Run setup (configures MCP automatically)
npm run setup
```

### Platform-Specific Instructions

#### macOS
```bash
# Install Node.js (if not already installed)
brew install node

# Install the MCP server
npm install -g browser-automation-mcp
browser-automation-mcp-setup

# Alternative: Manual installation
npm install
npm run install-mcp
```

#### Windows
```bash
# Install Node.js from https://nodejs.org/

# Open PowerShell as Administrator
npm install -g browser-automation-mcp
browser-automation-mcp-setup

# Alternative: Manual installation
npm install
npm run install-mcp
```

#### Linux
```bash
# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Install the MCP server
sudo npm install -g browser-automation-mcp
browser-automation-mcp-setup

# Alternative: Manual installation
npm install
npm run install-mcp
```

## 🔧 Post-Installation

1. **Restart your IDE** (VS Code/Cursor) to load the MCP server
2. The browser automation tools will be automatically available
3. Test with: Ask Cline to "navigate to google.com"

## 📖 Usage Examples

### Basic Navigation
```
Navigate to https://example.com
Take a screenshot of the page
Get the page title
```

### Form Automation
```
Navigate to https://example.com/login
Fill the username field with "testuser"
Fill the password field with "testpass"
Click the login button
```

### Advanced Automation
```
Navigate to https://example.com
Hover over the menu item
Wait for the dropdown to appear
Click the "Products" link
Take a screenshot
```

### Monitoring & Debugging
```
Navigate to https://example.com
Execute JavaScript: console.log('Page loaded')
Get console messages
Get network requests
```

### Verification
```
Navigate to https://example.com
Verify that the heading contains "Welcome"
Verify that the login button is visible
Take a screenshot if verification fails
```

## 🔍 Troubleshooting

### Server Not Found
```bash
# Rebuild the server
npm run build

# Re-run setup
npm run setup
```

### MCP Tools Not Available
1. Restart VS Code/Cursor completely
2. Check that the MCP settings file exists:
   - **macOS**: `~/Library/Application Support/Code/User/globalStorage/saoudrizwan.claude-dev/settings/cline_mcp_settings.json`
   - **Windows**: `%APPDATA%\Code\User\globalStorage\saoudrizwan.claude-dev\settings\cline_mcp_settings.json`
   - **Linux**: `~/.config/Code/User/globalStorage/saoudrizwan.claude-dev/settings/cline_mcp_settings.json`

### Permission Errors
```bash
# On macOS/Linux
sudo npm install -g browser-automation-mcp

# On Windows, run PowerShell as Administrator
npm install -g browser-automation-mcp
```

### Browser Won't Start
```bash
# Install Playwright browsers
npx playwright install chromium

# Or reinstall the package
npm uninstall -g browser-automation-mcp
npm install -g browser-automation-mcp
npm run setup
```

## 🏗️ Development

```bash
# Clone the repository
git clone https://github.com/nagappanm/browser-automation-mcp.git
cd browser-automation-mcp

# Install dependencies
npm install

# Development mode
npm run watch

# Test the server
npm run inspector

# Build for production
npm run build
```

## 📄 License

MIT License - see LICENSE file for details.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/your-repo/browser-automation-mcp/issues)
- **Discussions**: [GitHub Discussions](https://github.com/your-repo/browser-automation-mcp/discussions)

---

**Made with ❤️ for the MCP community**
