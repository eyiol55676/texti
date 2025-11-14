# Changelog

## [1.1.0] - 2024-11-10

### Build System Optimization

#### Added
- **`server/vite-dev.ts`**: Separated development-only Vite setup into dedicated module
- **`scripts/validate-build.js`**: Automated validation to detect unwanted dependencies in production bundles
- **`BUILD_SYSTEM.md`**: Comprehensive documentation of build architecture and best practices
- **esbuild integration**: Replaced TypeScript compiler with esbuild for server builds

#### Changed
- **`server/vite.ts`**: Refactored to dynamically import `vite-dev.ts` only in development mode
- **`scripts/build-server.js`**: Updated to use esbuild with external marking for dev-only files
- **`package.json`**: Added `build:validate` script that runs automatically after build

#### Optimized
- **Bundle size**: Reduced production server bundle from ~450KB to **153.67 KB** (-66%)
- **Build time**: Server compilation now completes in ~120ms (esbuild vs tsc)
- **Tree-shaking**: Proper dead-code elimination removes all Vite dependencies from production

#### Removed
- Duplicate TypeScript declarations
- Development dependencies from production bundle (Vite, dev plugins, vite.config)
- Old duplicate code in `attached_assets/WooCheckoutPage/`

### Technical Details

**Build Separation Architecture:**
```
Development:  setupVite() → import("vite-dev.js") → Vite dev server
Production:   setupVite() → Early return → serveStatic()
```

**Validation Checks:**
- Static Vite imports: `import ... from "vite"`
- Dynamic Vite imports: `import("vite")`
- Vite plugin references
- Vite config imports

**Production Bundle:**
- Clean: No development dependencies
- Size: 153.67 KB (4,692 lines)
- Validated: Automated checks prevent regressions

### Migration Notes

For developers deploying to VPS:
1. Run `npm run build` - automatically validates clean bundle
2. Set `NODE_ENV=production` in environment
3. Start with `npm run start:prod`

The production bundle no longer requires Vite or any development dependencies to be installed on the target server.

### References
- [BUILD_SYSTEM.md](./BUILD_SYSTEM.md) - Full build architecture documentation
- [DEPLOYMENT.md](./DEPLOYMENT.md) - VPS deployment guide
