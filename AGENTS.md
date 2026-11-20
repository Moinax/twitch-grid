# Twitch Grid

Public multi-stream Twitch viewer. Read README.md for features, the guest search API and hosting details.

- Production is `https://twitch.moinax.com` on the persistent DigitalOcean `apps-host`, not Vercel: the Vercel project was deleted. Deploy with `dots hosting deploy twitch-grid`; a git push deploys nothing. Host rules live in the dotfiles (`.claude/rules/apps-host.md`).
- Keep source code, identifiers, comments and documentation in English. Interface copy is French in the source, with English and Dutch in `src/services/translations.ts`.
- Use pnpm. Run `pnpm check`, `pnpm test:server` and `pnpm test` (headless Playwright) before shipping.
