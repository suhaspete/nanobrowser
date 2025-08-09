# Alpha Browser - Complete Documentation
*Made with love by Team Alpha* ❤️

## 📋 Table of Contents
1. [Overview](#overview)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [File-by-File Breakdown](#file-by-file-breakdown)
5. [How It Works](#how-it-works)
6. [Architecture](#architecture)
7. [Build Process](#build-process)
8. [Development Guide](#development-guide)
9. [Deployment](#deployment)

---

## 🌟 Overview

Alpha Browser is an AI-powered web automation Chrome extension that allows users to automate web tasks using natural language commands. It's built with React, TypeScript, and uses a multi-agent system with different AI models for planning, navigation, and validation.

### Key Features:
- **AI Web Automation**: Automate any web task using natural language
- **Multi-Agent System**: Planner, Navigator, and Validator agents working together
- **Chrome Extension**: Runs directly in your browser
- **Side Panel Interface**: Clean, modern UI for interaction
- **Speech-to-Text**: Voice input support
- **Task History**: Save and replay previous tasks
- **Flexible LLM Support**: Works with OpenAI, Anthropic, and other providers

---

## 📁 Project Structure

```
alpha-browser/
├── chrome-extension/           # Main extension configuration
├── pages/                     # UI Components
│   ├── content/              # Content script
│   ├── options/              # Settings page
│   └── side-panel/           # Main UI (sidebar)
├── packages/                 # Shared packages
│   ├── dev-utils/           # Development utilities
│   ├── hmr/                 # Hot module reload
│   ├── i18n/                # Internationalization
│   ├── schema-utils/        # Schema validation
│   ├── shared/              # Shared utilities
│   ├── storage/             # Data storage
│   ├── ui/                  # UI components
│   └── zipper/              # Build packaging
├── dist/                    # Built extension files
├── dist-zip/               # Packaged extension
└── node_modules/           # Dependencies
```

---

## 🔧 Core Components

### 1. **Chrome Extension Core** (`chrome-extension/`)
- **Purpose**: Main extension configuration and background service worker
- **Key Files**:
  - `manifest.js` - Extension manifest configuration
  - `src/background/` - Background service worker
  - `vite.config.mts` - Build configuration

### 2. **Side Panel** (`pages/side-panel/`)
- **Purpose**: Main user interface where users interact with the AI
- **Key Features**:
  - Chat interface for AI interaction
  - Task history and bookmarks
  - Settings access
  - Voice input support

### 3. **Options Page** (`pages/options/`)
- **Purpose**: Extension settings and configuration
- **Features**:
  - API key management
  - Model configuration
  - General settings

### 4. **Content Script** (`pages/content/`)
- **Purpose**: Injected into web pages to perform automation
- **Functions**:
  - DOM manipulation
  - Element interaction
  - Page analysis

---

## 📄 File-by-File Breakdown

### Root Level Files

#### `package.json`
```json
{
  "name": "alpha-browser",
  "version": "0.1.8",
  "description": "AI web automation tool - Made with love by Team Alpha"
}
```
- **Purpose**: Main project configuration
- **Contains**: Dependencies, scripts, project metadata
- **Key Scripts**:
  - `pnpm build` - Build the extension
  - `pnpm dev` - Development mode
  - `pnpm zip` - Create distribution package

#### `README.md`
- **Purpose**: Project documentation and setup instructions
- **Contains**: Installation guide, features, usage examples
- **Audience**: Developers and users

#### `turbo.json`
- **Purpose**: Turborepo configuration for monorepo management
- **Contains**: Build pipeline definitions, caching rules

### Chrome Extension (`chrome-extension/`)

#### `manifest.js`
```javascript
const manifest = {
  manifest_version: 3,
  name: '__MSG_extensionName__',
  description: '__MSG_extensionDescription__',
  permissions: ['storage', 'scripting', 'tabs', 'activeTab', 'debugger'],
  background: {
    service_worker: 'background.iife.js',
    type: 'module'
  },
  side_panel: {
    default_path: 'side-panel/index.html'
  }
}
```
- **Purpose**: Extension configuration and permissions
- **Key Features**:
  - Defines extension metadata
  - Sets up permissions for web access
  - Configures side panel and background worker

#### `src/background/index.ts`
- **Purpose**: Background service worker (main extension logic)
- **Functions**:
  - Handles communication between components
  - Manages AI agent execution
  - Coordinates web automation tasks
  - Handles speech-to-text processing

### Side Panel (`pages/side-panel/`)

#### `src/SidePanel.tsx`
- **Purpose**: Main UI component for user interaction
- **Key Features**:
  - Chat interface with AI agents
  - Welcome screen for new users
  - Task history management
  - Voice input controls
  - Settings integration

#### `src/components/MessageList.tsx`
- **Purpose**: Displays conversation history
- **Features**:
  - Shows messages from different agents (User, Planner, Navigator, Validator)
  - Handles message formatting and timestamps
  - Supports progress indicators

#### `src/components/ChatInput.tsx`
- **Purpose**: User input component
- **Features**:
  - Text input for commands
  - Voice recording button
  - Send/stop controls
  - Command suggestions

#### `src/components/ChatHistoryList.tsx`
- **Purpose**: Manages saved chat sessions
- **Features**:
  - Lists previous conversations
  - Session management (delete, bookmark)
  - Search and filter capabilities

#### `src/components/BookmarkList.tsx`
- **Purpose**: Favorite prompts management
- **Features**:
  - Save frequently used commands
  - Drag-and-drop reordering
  - Quick access to common tasks

### Options Page (`pages/options/`)

#### `src/Options.tsx`
- **Purpose**: Main settings interface
- **Sections**:
  - Model Configuration
  - API Keys Management
  - General Settings
  - About Information

#### `src/components/ModelSettings.tsx`
- **Purpose**: AI model configuration
- **Features**:
  - Configure different models for each agent
  - API key input and validation
  - Model-specific settings

#### `src/components/GeneralSettings.tsx`
- **Purpose**: General extension settings
- **Features**:
  - Replay settings
  - UI preferences
  - Performance options

### Content Script (`pages/content/`)

#### `src/index.ts`
- **Purpose**: Injected into web pages for automation
- **Functions**:
  - DOM element detection and interaction
  - Page content analysis
  - Form filling and clicking
  - Screenshot capture

### Packages (`packages/`)

#### `storage/` - Data Management
- **Purpose**: Handles all data storage and retrieval
- **Key Files**:
  - `lib/chatHistory.ts` - Chat session storage
  - `lib/agentModel.ts` - AI model configurations
  - `lib/generalSettings.ts` - Extension settings
  - `lib/prompt/favorites.ts` - Bookmark management

#### `i18n/` - Internationalization
- **Purpose**: Multi-language support
- **Files**:
  - `locales/en/messages.json` - English translations
  - `genenrate-i18n.mjs` - Translation build script

#### `ui/` - Shared UI Components
- **Purpose**: Reusable React components
- **Components**:
  - Common buttons, inputs, modals
  - Consistent styling and theming

#### `shared/` - Utilities
- **Purpose**: Common utilities and helpers
- **Contains**:
  - Type definitions
  - Helper functions
  - Constants

---

## ⚙️ How It Works

### 1. **User Interaction Flow**
```
User Input → Side Panel → Background Worker → AI Agents → Web Automation → Results
```

### 2. **Multi-Agent System**
- **Planner Agent**: Analyzes the task and creates a step-by-step plan
- **Navigator Agent**: Executes actions on the webpage (clicking, typing, etc.)
- **Validator Agent**: Verifies that actions were completed successfully

### 3. **Communication Architecture**
```
Side Panel ←→ Background Worker ←→ Content Script ←→ Web Page
     ↓              ↓                    ↓
  User Interface   AI Processing    DOM Manipulation
```

### 4. **Task Execution Process**
1. User enters a natural language command
2. Background worker receives the task
3. Planner agent analyzes and breaks down the task
4. Navigator agent performs actions on the webpage
5. Validator agent checks if actions were successful
6. Results are displayed to the user

---

## 🏗️ Architecture

### Extension Architecture
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Side Panel    │    │  Background     │    │  Content Script │
│   (React UI)    │◄──►│  Service Worker │◄──►│  (DOM Access)   │
│                 │    │  (AI Agents)    │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Storage API   │    │   AI APIs       │    │   Web Page      │
│   (Chrome)      │    │   (OpenAI, etc) │    │   (Target)      │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

### Data Flow
```
User Command → Task Analysis → Action Planning → Web Interaction → Result Validation → User Feedback
```

---

## 🔨 Build Process

### Development Build
```bash
pnpm install          # Install dependencies
pnpm dev              # Start development server with hot reload
```

### Production Build
```bash
pnpm build            # Build all components
pnpm zip              # Create distribution package
```

### Build Pipeline (Turborepo)
1. **Clean**: Remove old build files
2. **Ready**: Prepare shared packages
3. **Build**: Compile TypeScript and bundle assets
4. **Package**: Create final extension files

---

## 👨‍💻 Development Guide

### Getting Started
1. **Clone the repository**
2. **Install dependencies**: `pnpm install`
3. **Start development**: `pnpm dev`
4. **Load extension**: Chrome → Extensions → Developer Mode → Load Unpacked → Select `dist` folder

### Key Development Files
- **Side Panel Development**: `pages/side-panel/src/SidePanel.tsx`
- **Background Logic**: `chrome-extension/src/background/index.ts`
- **Storage Management**: `packages/storage/lib/`
- **UI Components**: `packages/ui/lib/`

### Adding New Features
1. **UI Changes**: Modify components in `pages/side-panel/src/`
2. **Background Logic**: Update `chrome-extension/src/background/`
3. **Storage**: Add new storage functions in `packages/storage/`
4. **Build**: Run `pnpm build` to test changes

### Debugging
- **Side Panel**: Use Chrome DevTools on the side panel
- **Background**: Chrome → Extensions → Alpha Browser → Service Worker → Inspect
- **Content Script**: DevTools → Console (on target webpage)

---

## 🚀 Deployment

### Distribution Methods
1. **Developer Mode**: Direct installation from `dist` folder
2. **Zip Distribution**: Share `extension-[timestamp].zip` file
3. **GitHub Releases**: Upload zip to GitHub releases
4. **Alternative Stores**: Microsoft Edge Add-ons, Firefox Add-ons

### File Structure for Distribution
```
extension-[timestamp].zip
├── manifest.json              # Extension manifest
├── background.iife.js         # Background service worker
├── side-panel/
│   ├── index.html            # Side panel HTML
│   └── assets/               # CSS and JS bundles
├── options/
│   ├── index.html            # Settings page
│   └── assets/               # CSS and JS bundles
├── content/
│   └── index.iife.js         # Content script
├── _locales/
│   └── en/messages.json      # Translations
└── icons/                    # Extension icons
```

---

## 🔧 Configuration Files

### Key Configuration Files
- **`turbo.json`**: Monorepo build configuration
- **`tsconfig.json`**: TypeScript configuration
- **`vite.config.mts`**: Build tool configuration (per package)
- **`tailwind.config.ts`**: CSS framework configuration
- **`package.json`**: Dependencies and scripts

### Environment Variables
- **`__DEV__`**: Development mode flag
- **`__FIREFOX__`**: Firefox build flag
- **`__OPERA__`**: Opera build flag

---

## 📊 Performance & Optimization

### Build Optimization
- **Tree Shaking**: Removes unused code
- **Code Splitting**: Separates chunks for better loading
- **Minification**: Reduces file sizes
- **Caching**: Turborepo caches build results

### Runtime Optimization
- **Lazy Loading**: Components load on demand
- **Memory Management**: Proper cleanup of resources
- **Connection Management**: Efficient communication between components

---

## 🛠️ Troubleshooting

### Common Issues
1. **Extension not loading**: Check manifest.json syntax
2. **Side panel not opening**: Verify permissions in manifest
3. **AI not responding**: Check API keys in settings
4. **Build failures**: Clear cache with `pnpm clean`

### Debug Commands
```bash
pnpm clean              # Clean all build files
pnpm type-check         # Check TypeScript errors
pnpm lint               # Check code quality
pnpm build              # Full rebuild
```

---

## 📈 Future Enhancements

### Planned Features
- **More AI Providers**: Support for additional LLM APIs
- **Advanced Automation**: Complex workflow support
- **Team Collaboration**: Shared prompts and tasks
- **Analytics**: Usage tracking and optimization
- **Mobile Support**: Responsive design improvements

---

## 💝 Team Alpha Credits

This extension was lovingly crafted by Team Alpha with attention to detail, user experience, and powerful AI automation capabilities. Every component has been designed to work seamlessly together to provide the best web automation experience.

**Made with ❤️ by Team Alpha**

---

*This documentation covers the complete Alpha Browser extension architecture, from individual files to the overall system design. Use this as your reference guide for understanding, developing, and extending the extension.*