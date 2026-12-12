# DreamByte Mail

Web client prototype for DreamByte Mail by DreamByte Studios.

## Stack
- GitHub Pages for the static web client
- Supabase Auth + PostgreSQL for accounts and mail data
- Cloudflare Workers / Email Routing for edge logic and (when a verified domain is available) inbound email routing

## Current state
The first UI milestone includes responsive mail-client styling and Supabase email/password authentication. Message composition is currently a UI placeholder; it does not send email yet.

**Important:** an internal DreamByte address is not automatically a public SMTP mailbox. Receiving mail from external providers requires a domain/subdomain with controllable DNS and valid MX records. Cloudflare Email Routing forwards incoming mail to verified destination addresses; it is not a standalone hosted inbox or outbound SMTP service.

## Deploy
GitHub Pages is configured to serve the repository root. Open the Pages URL from the repository settings after the first deployment completes.

The Supabase URL and publishable key in the client are public client configuration. Never put a Supabase service-role key or Cloudflare API token in browser code.

## Authentication troubleshooting
- The Supabase project must have Email/Password authentication enabled under **Authentication > Providers**.
- Email confirmation must be considered when registering: with confirmation enabled, the user must verify the confirmation email before signing in.
- The GitHub Pages URL must be allowed in Supabase under **Authentication > URL Configuration > Redirect URLs**.
- `mail_addresses` and `mail_messages` must exist with policies that allow each authenticated user to create and read their own mailbox data.
