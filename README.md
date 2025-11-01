# Browser Use Travel Planner

An npm project that uses Browser Use SDK to search for flights based on user preferences.

## Features

- **Secure API Token Storage**: On first run, prompts for your Browser Use API token and stores it securely
- **Automatic Token Management**: Subsequent runs use the stored token automatically
- **Travel Planning**: Automatically searches for flights based on predefined preferences

## Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd yc-cofounder-matching-exporting-csv
```

2. Install dependencies:
```bash
npm install
```

## Usage

Run the application:
```bash
npm start
```

On first run, you'll be prompted to enter your Browser Use API token. The token will be stored securely in `.browser-use-token` file and used automatically for subsequent runs.

## Configuration

You can modify the travel preferences in `src/index.ts`:

```typescript
const PERSON: Person = {
  name: "Kate Yanchenko",
  location: "SF, CA",
  loves: "Exploring new places like Slovenia.",
};

const TODAY = "2025-11-01";
```

## Project Structure

```
.
├── src/
│   ├── index.ts      # Main application entry point
│   ├── config.ts     # API token management
│   └── types.ts      # TypeScript type definitions
├── package.json
├── tsconfig.json
└── README.md
```

## Security

The API token is stored in `.browser-use-token` with read-only permissions (0600). This file is automatically added to `.gitignore` to prevent accidental commits of your API key.

## Development

Build the TypeScript code:
```bash
npm run build
```

The compiled JavaScript will be in the `dist/` directory.

## License

ISC

# browser_use_yc_cofounders_people
