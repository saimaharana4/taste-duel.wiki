# Security & Privacy

Taste Duel uses guest sessions rather than accounts. Nicknames are labels, not login identities; duplicate names do not merge sessions. A nickname is visible to people who receive the relevant invitation or shared result, so choose one you are comfortable sharing.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/saimaharana4/taste-duel/assets/visuals/security-privacy.png" alt="Guest cookie, public web, IAM-private API, and PostgreSQL ownership boundaries; expiry blocks access before bounded cleanup and backups follow separate retention." width="100%"></p>

- Session credentials use host-scoped, secure, HttpOnly cookies. Requests are subject to origin and ownership checks.
- The web service forwards permitted requests to an IAM-private API. Provider and database secrets stay server-side.
- PostgreSQL row-level security and transaction ownership help isolate guest data. Playable responses do not reveal answers or future rounds before acceptance.
- Invitation holders can see the allowed invitation information, including the challenger's name, seed and score. Social metadata remains generic; recipient results are participant-scoped.
- Nicknames are validated and rendered as text. Operational events use restricted fields rather than placing names or credentials in analytics.

## Expiry and deletion

Unlinked guest sessions and unanswered invitations expire after one hour of inactivity. A linked friend's activity can preserve the data needed for their replay; hard expiry and revocation still apply. Expired or revoked data is inaccessible before physical cleanup. Scheduled bounded cleanup removes eligible records and their dependencies; failures or backlog can delay deletion.

Live deletion does not immediately erase retained backups or shrink provisioned database storage. Backups follow their own retention policy. Clearing a guest session removes access under the session policy.

These controls reduce exposure; they are not a guarantee of zero risk. [Retention details](https://github.com/saimaharana4/taste-duel/blob/main/src/guide/named-challenges.md) | [Asset notices](https://github.com/saimaharana4/taste-duel/blob/main/src/attribution/README.md)
