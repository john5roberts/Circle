# Circle

Circle uses the same architecture as Lesson Builder 0.98: a session-approved copy; a named JSON file and catalog on GitHub; a Cloudflare Worker using GitHub OAuth to authorize publishing; a repository-scoped write token held only by the Worker. The existing Lesson Builder deployment, credentials and snippets are not changed.

## Use
- In Song Builder, add chords and commit any extensions or transitions, then tap **Save**.
- Enter a title. **Save** keeps the approved song in this browser tab's session. **Publish** writes it permanently to GitHub after sign-in, using the same redirect/resume mechanism as Lesson Builder.
- **Recall** shows the approved session copy and the published catalog. **Edit** restores the original authored key sections into Song Builder; **Player** loads a separate copy into Circle for practice. The Progression Selector has a **Built Songs** button for the same catalog.
- Saved data stores the original composition, key designations, relative-minor centers, extensions, bass notes, forced full chord labels, beat order, tempo, notation and accompaniment selections. Song Builder compositions are 4/4. Player-only practice edits/transpositions are not written back to an authored composition.
- A new publish creates a new, named file rather than silently overwriting a published song. GitHub Pages may take time to rebuild its catalog. The session copy is available immediately.

## One-time installation on GitHub Pages
1. In your existing Circle repository's Pages publishing folder, replace the app HTML with this index.html (or retain your existing app filename and use the exact URL in the Worker configuration).
2. Place circle-publish-config.js next to the HTML. **Create built-songs/index.json only if it does not already exist**. Keep all existing Circle samples, Circle_song_library.json, and any previously published songs. This is an app update, not a full replacement of your Circle repository.
3. Deploy a separate Cloudflare Worker using the supplied publisher-worker source. The separate Worker is intentional: the current Lesson Builder Worker is configured to write to one repository, returns to the Lesson Builder URL, and accepts only lesson packets. Do not replace the live Lesson Builder Worker.
4. Edit publisher-worker/wrangler.toml: set the Circle repository's actual owner and name, your authorized GitHub username, and the exact public Circle URL. Use the default branch of the Circle repository as the GitHub Pages source; the Worker writes to that branch. This package assumes the site is published from the repository root (not /docs); the built-songs folder must be next to the HTML.
5. Create a fine-grained GitHub personal access token limited to the Circle repository, **Contents: Read and write**. Set as a Cloudflare Worker secret named REPO_WRITE_TOKEN.
6. Create a GitHub OAuth app for this Circle publisher. Its callback is https://YOUR-CIRCLE-WORKER.workers.dev/auth/callback. Set the OAuth application's client ID and secret as Cloudflare Worker secrets GITHUB_CLIENT_ID and GITHUB_CLIENT_SECRET. The OAuth identity check requests only read:user; the repository token is separate.
7. Generate a long random independent SESSION_SECRET and set it as a Worker secret. Never copy these secrets into GitHub, public JavaScript or chat.
8. Deploy the Worker (Wrangler: npx wrangler deploy from publisher-worker/, or configure the Worker in the Cloudflare dashboard), and set window.CIRCLE_PUBLISH_API in the public config to its actual URL. With Wrangler, the secrets can be configured via npx wrangler secret put SECRET_NAME. If the Worker URL is not known in advance, deploy first, create the OAuth app with the deployed callback, then add secrets.
9. Check https://YOUR-CIRCLE-WORKER.workers.dev/health returns configured:true. Open Circle from its actual GitHub Pages URL, create a short original test song, save locally, publish, sign in, and test Recall from another device. The Worker allows publishing from the configured Pages origin only. Local HTML previews may support the session copy, but live GitHub publishing requires the hosted site.

## Privacy and preservation
**Published songs are GitHub repository files. If the repository or Pages catalog is public, the compositions are public.** Sign-in protects writes, not reads. The Worker contains no real credentials or account configuration; it cannot publish until you connect it. Keep the song catalog and JSON files through app upgrades. Do not upload the empty seed catalog over a populated catalog.

The app and Worker were syntax-checked; automated tests exercised saved-song reconstruction, relative-minor centers, return-to-key markers, repeat beats, extensions, bass and the authorized Worker publishing/catalog update flow using a mocked GitHub API. Real GitHub sign-in, Pages deployment and iPhone touch interactions have not been verified.
