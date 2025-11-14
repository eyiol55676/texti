# Build System Architecture

## Overview
Giorgianego uses a sophisticated build system that separates development and production dependencies, ensuring lean production bundles free from dev-only tooling.

## Build Process

### Development Mode (`npm run dev`)
1. Runs Express server with `NODE_ENV=development`
2. Dynamically imports `server/vite-dev.ts` which contains:
   - Vite dev server configuration
   - HMR (Hot Module Replacement)
   - Development middleware
3. Vite serves frontend with instant updates

### Production Mode (`npm run build`)

#### Frontend Build (`vite build`)
- Compiles React/TypeScript to optimized static assets
- Output: `dist/public/` directory
- Code splitting, minification, asset optimization

#### Server Build (`scripts/build-server.js`)
- Uses **esbuild** instead of TypeScript compiler for:
  - Better tree-shaking
  - Dead code elimination
  - Faster compilation (~120ms)
- **External Marking**: Dev-only files marked as external
  - `server/vite-dev.ts` - Never bundled
  - `vite.config.js` - External reference only
- **Output**: `dist/server/index.js` (~154KB)

## Dev-Only Code Separation

### Architecture Pattern
```
server/vite.ts (Production-safe)
└── import("./vite-dev.js") ← Only in development
    └── server/vite-dev.ts (Dev-only, external)
        ├── import("vite")
        ├── import("vite.config.js")
        └── import("nanoid")
```

### Key Files

**`server/vite.ts`** (Production-safe)
```typescript
export async function setupVite(app: Express, server: Server) {
  if (process.env.NODE_ENV !== "development") {
    return; // Early exit prevents any imports
  }
  
  // Only executes in development
  const { setupViteDev } = await import("./vite-dev.js");
  await setupViteDev(app, server);
}
```

**`server/vite-dev.ts`** (Dev-only)
```typescript
import { createServer as createViteServer } from "vite";
import viteConfig from "../vite.config.js";

export async function setupViteDev(app: Express, server: Server) {
  // Full Vite setup logic here
}
```

**`scripts/build-server.js`** (esbuild config)
```javascript
{
  plugins: [{
    name: 'exclude-dev-files',
    setup(build) {
      build.onResolve({ filter: /vite-dev/ }, () => ({
        path: args.path,
        external: true  // Don't bundle, keep as require()
      }));
    }
  }]
}
```

## Build Validation

### Automated Checks (`npm run build:validate`)
The `scripts/validate-build.js` script scans `dist/server/index.js` for:

1. **Static Vite imports**: `import ... from "vite"`
2. **Dynamic Vite imports**: `import("vite")`
3. **Vite plugin imports**: `@vitejs/*`, `@replit/vite-plugin-*`
4. **Vite config imports**: `vite.config`

If any unwanted imports are found, the build fails with detailed errors.

### CI/CD Integration
Add to your deployment pipeline:
```bash
npm run build
# Build automatically runs validation
# Fails if dev dependencies detected
```

## Production Deployment

### VPS Deployment
```bash
# Build creates clean production bundle
npm run build

# Start production server
NODE_ENV=production npm run start:prod

# Bundle is self-contained, no Vite needed
# vite-dev.ts import never executes (gated by NODE_ENV)
```

### Runtime Behavior

**Development** (`NODE_ENV=development`)
```
setupVite() → import("./vite-dev.js") → Vite dev server starts
```

**Production** (`NODE_ENV=production`)
```
setupVite() → Early return → serveStatic() → Express serves dist/public
```

## Bundle Analysis

### Before Optimization
- Server bundle: 2955 lines
- Included: Vite, dev plugins, duplicate declarations
- Size: ~450KB+

### After Optimization
- Server bundle: 4692 lines (clean code)
- Size: **153.67 KB**
- No Vite dependencies
- No dev-only code

### External Dependencies (Runtime)
```json
{
  "express": "^4.18.2",
  "pg": "^8.11.3",
  "drizzle-orm": "^0.29.0",
  "ioredis": "^5.3.2",
  "bull": "^4.12.0"
  // ... other production deps
}
```

## Maintenance Guide

### Adding Dev-Only Code
1. Place code in `server/vite-dev.ts`
2. Import only within `NODE_ENV` guards
3. Mark as external in `scripts/build-server.js`
4. Run `npm run build:validate` to verify

### Troubleshooting

**Build fails with "unwanted imports"**
- Check `dist/server/index.js` for Vite references
- Ensure dev imports are in `vite-dev.ts`
- Verify esbuild external configuration

**Production fails to start**
- Check `NODE_ENV=production` is set
- Verify `dist/public` exists (run `npm run build`)
- Check database connection and Redis availability

**Development HMR not working**
- Verify `NODE_ENV=development`
- Check `server/vite-dev.ts` has correct Vite config
- Ensure port 5000 is available

## Best Practices

1. **Never import Vite** in production code paths
2. **Use NODE_ENV guards** for all dev-only logic
3. **Mark dev files external** in esbuild config
4. **Run validation** before deployment
5. **Keep bundles small** - monitor `dist/server/index.js` size
6. **Document changes** to build system in this file

## References
- esbuild docs: https://esbuild.github.io/
- Vite SSR guide: https://vitejs.dev/guide/ssr
- Node.js production best practices
