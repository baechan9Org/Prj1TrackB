# Salesforce DX Project: my-sf-devopsTest

## Project Overview

A Salesforce DX (Developer Experience) project using **Salesforce API v66.0**. Contains Lightning Web Components (LWC), Aura components, Apex classes, and triggers organized in the `force-app/main/default/` directory.

## Key Technologies & Tools

- **LWC (Lightning Web Components)**: Modern Salesforce UI framework in `force-app/main/default/lwc/`
- **Aura Components**: Legacy Salesforce components in `force-app/main/default/aura/`
- **Apex**: Server-side language for business logic in `force-app/main/default/classes/` and triggers
- **Testing**: Jest for LWC unit tests (`sfdx-lwc-jest`)
- **Code Quality**: ESLint (LWC/Aura), Prettier, Husky pre-commit hooks
- **Package Management**: npm with Salesforce CLI integration

## Essential Commands

```bash
npm run test              # Run Jest tests for LWC components
npm run test:unit        # Alias for test
npm run test:unit:watch  # Watch mode for development
npm run test:unit:coverage  # Generate coverage report
npm run lint             # ESLint check for aura and lwc
npm run prettier         # Format all files
npm run prettier:verify  # Check formatting without changes
```

## Project Structure

```
force-app/main/default/
├── lwc/                  # Lightning Web Components
├── aura/                 # Aura components
├── classes/              # Apex classes
├── triggers/             # Apex triggers
├── objects/              # Object definitions
├── layouts/              # Page layouts
├── permissionsets/       # Permission sets
├── flexipages/           # Flexible page layouts
├── applications/         # Lightning apps
├── staticresources/      # Static files
├── contentassets/        # Content assets
└── tabs/                 # Custom tabs
```

## Code Style & Conventions

- **Prettier**: Formats all code (cls, js, html, css, xml, yaml, json, markdown)
- **ESLint**: Validates JavaScript in LWC and Aura components
- **Pre-commit Hooks**: Husky runs prettier and eslint before commits (via lint-staged)
- **File Extensions**: `.js` (LWC/Aura), `.cls` (Apex), `.trigger` (Apex triggers), `.xml` (metadata)

## Development Workflow

1. **Create Components**: Add files to `force-app/main/default/{lwc|aura}/`
2. **Write Tests**: Place Jest tests alongside LWC components
3. **Format Code**: Run `npm run prettier` before committing
4. **Lint**: Run `npm run lint` to catch JavaScript issues
5. **Pre-commit**: Husky automatically runs prettier and tests on commit

## Important Notes

- **No Git History**: Repository not yet initialized locally—follow GitHub setup when adding features
- **Metadata Format**: All Salesforce metadata must follow XML format and Salesforce conventions
- **Salesforce CLI**: Use `sfdx` commands for deployment and authentication (not automated)
- **Testing Strategy**: Focus on LWC unit tests; Apex testing typically handled via CLI

## Common Patterns

**LWC Component Structure:**
```
lwc/myComponent/
├── myComponent.js       # Component logic
├── myComponent.html     # Template
├── myComponent.css      # Styles
└── __tests__/myComponent.test.js  # Jest tests
```

**Apex Class Template:**
```apex
public class MyClass {
    // implementation
}
```

## When You Encounter...

- **Test failures**: Check `./__tests__/` for test files; run `npm run test:unit:debug` for debugging
- **Formatting issues**: Run `npm run prettier` to auto-fix
- **Lint errors**: Fix or disable rules in `.eslintrc` (ESLint config)
- **Missing components**: Check `force-app/main/default/` for the component type needed
