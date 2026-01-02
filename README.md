# Progress Tracker

A beautiful and intuitive weekly progress tracker app built with React, TypeScript, Tailwind CSS, and Vite.

## Features

- ✅ **Weekly Target Management** - Add, edit, and delete weekly goals
- 📊 **Visual Progress Tracking** - See your daily completion status at a glance
- 🎨 **Color-Coded Targets** - Each target has its own unique color
- 💾 **Local Storage** - Your data persists across browser sessions
- 🎯 **Demo Data** - Load example targets to see the app in action
- ⚡ **Fast & Responsive** - Built with Vite for lightning-fast development and build times
- 🌙 **Dark Mode Ready** - Pre-configured CSS variables for theme switching

## Getting Started

### Prerequisites

- Node.js 16+ and npm/yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open your browser and navigate to `http://localhost:5173`

### Building for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

## Project Structure

```
src/
├── components/
│   ├── ui/                 # Reusable UI components
│   │   ├── button.tsx
│   │   ├── input.tsx
│   │   └── tooltip.tsx
│   └── TargetSidebar.tsx   # Main sidebar component
├── types/
│   └── tracker.ts          # TypeScript types
├── lib/
│   └── utils.ts            # Utility functions
├── App.tsx                 # Main app component
├── main.tsx                # React entry point
└── index.css               # Global styles
```

## Usage

1. **Add a Target** - Type in the input field and click the plus button or press Enter
2. **Edit a Target** - Hover over a target and click the edit icon
3. **Delete a Target** - Hover over a target and click the trash icon
4. **Track Daily Progress** - Click the checkmark button for each day to mark completion
5. **Load Demo Data** - Click "Load Demo Data" when no targets exist to see example data

## Technologies Used

- **React 18** - UI framework
- **TypeScript** - Type-safe JavaScript
- **Tailwind CSS** - Utility-first CSS framework
- **Vite** - Next-generation build tool
- **Lucide React** - Beautiful icons
- **Radix UI** - Headless UI primitives
- **shadcn/ui** - Component library

## Customization

### Colors

Modify the `COLORS` array in `src/App.tsx` to change the available target colors.

### Tailwind Theme

Edit `tailwind.config.js` to customize the design tokens, colors, and other theme properties.

## License

MIT

## Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request.
