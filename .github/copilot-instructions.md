<!-- Use this file to provide workspace-specific custom instructions to Copilot. For more details, visit https://code.visualstudio.com/docs/copilot/copilot-customization#_use-a-githubcopilotinstructionsmd-file -->

# Playwright Project Guidelines

This is a Playwright end-to-end testing project with TypeScript support.

## Project Overview
- **Type**: End-to-end testing framework
- **Language**: TypeScript
- **Test Framework**: Playwright
- **Browser Support**: Chromium, Firefox, WebKit

## Development Workflow

### Running Tests
- `npm test` - Run all tests
- `npm run test:ui` - Interactive UI mode for test development
- `npm run test:debug` - Debug mode with browser console access
- `npm run test:headed` - Run with visible browser windows

### Test Organization
- Tests are located in the `tests/` directory
- Use `.spec.ts` file extension for test files
- Each test file should focus on a specific feature or page

### Writing Good Tests
- Use page objects pattern for complex interactions
- Keep tests focused and independent
- Use descriptive test names
- Leverage Playwright's built-in locators (role-based, text-based)

## Key Configuration Files
- `playwright.config.ts` - Main Playwright configuration
- `package.json` - Dependencies and scripts
- `tsconfig.json` - TypeScript settings

## Common Tasks

### Add a new test
1. Create a new file in `tests/` directory with `.spec.ts` extension
2. Import test and expect from '@playwright/test'
3. Write your test using the test() function

### Run tests against specific browser
Edit `playwright.config.ts` and enable/disable projects in the projects array.

### Configure base URL
Uncomment and set `baseURL` in the `use` section of `playwright.config.ts`

## Branching Strategy
- Tests should pass before merging to main
- Create feature branches for new test suites
