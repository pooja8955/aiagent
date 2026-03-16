# Playwright Testing Project

This is a Playwright testing project set up with TypeScript support for modern end-to-end testing.

## Installation

Install dependencies using npm:

```bash
npm install
```

## Running Tests

### Run all tests
```bash
npm test
```

### Run tests in UI mode
```bash
npm run test:ui
```

### Run tests in debug mode
```bash
npm run test:debug
```

### Run tests in headed mode (with browser windows visible)
```bash
npm run test:headed
```

### View test report
```bash
npm run report
```

## Project Structure

```
.
├── tests/                   # Test files directory
│   └── example.spec.ts     # Example test file
├── playwright.config.ts    # Playwright configuration
├── package.json            # Project dependencies and scripts
├── tsconfig.json          # TypeScript configuration
└── README.md              # This file
```

## Writing Tests

Tests are located in the `tests/` directory with `.spec.ts` extension. Here's a basic test structure:

```typescript
import { test, expect } from '@playwright/test';

test('example test', async ({ page }) => {
  await page.goto('https://example.com');
  // Your test assertions here
  await expect(page).toHaveTitle(/Example/);
});
```

## Configuration

Edit `playwright.config.ts` to:
- Change test directory
- Add more browsers
- Configure test timeouts
- Set up test reporters
- Configure base URL for your application

## Resources

- [Playwright Documentation](https://playwright.dev)
- [Playwright Best Practices](https://playwright.dev/docs/best-practices)
- [API Reference](https://playwright.dev/docs/api/class-browser)

## License

ISC
