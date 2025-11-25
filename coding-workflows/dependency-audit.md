# Dependency Audit and Build Verification

**Purpose:**
To perform a comprehensive dependency audit and build verification for a pnpm workspace, ensuring configuration correctness, missing dependencies are found, and builds succeed.

**Date Last Updated:**
2025-11-25

---

## The Prompt

```markdown
I need you to perform a comprehensive dependency audit and build verification for this pnpm workspace. Please:

1. **Check Build Configuration:**
   - Verify `amplify.yml` exists and has correct pnpm setup
   - Ensure build commands match package.json scripts

2. **Scan for Missing Dependencies:**
   - Search all TypeScript/JavaScript files for import statements
   - Cross-reference imports against package.json dependencies
   - Pay special attention to:
     * @tiptap/* packages (core, pm, extensions)
     * @radix-ui/* components
     * Any imports from node_modules that aren't declared

3. **Verify Lockfile Sync:**
   - Run `pnpm install` to ensure pnpm-lock.yaml is current
   - Check if lockfile matches package.json exactly

4. **Run Production Build Test:**
   - Execute `pnpm run build` locally
   - Capture and fix ALL build errors (not just the first one)
   - Continue until build succeeds completely

5. **Check for Common Issues:**
   - Missing peer dependencies
   - Imports using barrel exports vs direct imports
   - Custom extensions requiring explicit package declarations
   - TypeScript type packages (@types/*)

6. **Commit and Deploy:**
   - Stage package.json, pnpm-lock.yaml, and any config changes
   - Create descriptive commit message
   - Push to appropriate branch

Please run through all steps systematically and fix any issues found. Don't stop after the first error - catch everything in one pass.
```
