# Clerk Plugin for Cursor

The Clerk plugin for [Cursor](https://cursor.com) gives Cursor the tools and skills needed to work effectively with Clerk authentication.

## What's Included

- **MCP Server** - Remote connection to the Clerk MCP server to create and inspect applications, create and update users and their metadata, list organizations and inspect memberships, configure instances, and set up production with domain and DNS checks. Also includes SDK snippets and quickstart guides.
- **Skills** - Agent skills from [clerk/skills](https://github.com/clerk/skills) for setup, custom UI, framework patterns, mobile SDKs, organizations, billing, webhooks, and testing

The MCP server requires OAuth sign-in with your Clerk account. In Cursor, authenticate the server through your browser, select a workspace, and approve the requested permissions. See the [Clerk MCP guide](https://clerk.com/docs/guides/ai/mcp/clerk-mcp-server) for setup and the maintained tool catalog.

## Skills

| Skill | Purpose |
|-------|---------|
| `clerk` | Router - automatically routes to the right skill based on your task |
| `clerk-setup` | Add Clerk authentication to any supported framework |
| `clerk-migrate` | Migrate users into Clerk from another auth provider or between Clerk instances |
| `clerk-backend-api` | Browse and execute Clerk Backend API requests |
| `clerk-cli` | Run the Clerk CLI for user, org, and instance management, webhook testing, and logs |
| `clerk-custom-ui` | Custom sign-in/sign-up flows and appearance |
| `clerk-nextjs-patterns` | Advanced Next.js patterns - proxy, Server Actions, caching |
| `clerk-react-patterns` | React SPA patterns with hooks and protected routes |
| `clerk-astro-patterns` | Astro middleware, SSR pages, islands, and API routes |
| `clerk-nuxt-patterns` | Nuxt 3 middleware, composables, server API routes, and SSR |
| `clerk-vue-patterns` | Vue 3 composables, router guards, and Pinia integration |
| `clerk-react-router-patterns` | React Router v7 loaders, actions, SSR, and protected routes |
| `clerk-tanstack-patterns` | TanStack React Start server functions and route guards |
| `clerk-chrome-extension-patterns` | Chrome Extension popup, sidepanel, sync host, and server auth |
| `clerk-android` | Native Android auth with Kotlin and Jetpack Compose |
| `clerk-expo` | Native Expo auth with prebuilt and custom flows |
| `clerk-swift` | Native Swift and iOS auth with ClerkKit and ClerkKitUI |
| `clerk-orgs` | Multi-tenant B2B organizations with RBAC |
| `clerk-billing` | Subscription management, plans, checkout, and billing webhooks |
| `clerk-webhooks` | Real-time events and data syncing |
| `clerk-testing` | E2E testing with Playwright/Cypress |

## Development

This repo uses a git submodule for shared agent skills.

After cloning, initialize the submodule:

```bash
git submodule update --init --recursive
```

To update the submodule:

```bash
git submodule update --remote submodules/skills
git add submodules/skills
git commit -m "chore: update skills submodule"
```

## Resources

- [Clerk Docs](https://clerk.com/docs)
- [Dashboard](https://dashboard.clerk.com)
- [Discord](https://clerk.com/discord)
- [clerk/skills](https://github.com/clerk/skills) - Skills source repository

## License

MIT
