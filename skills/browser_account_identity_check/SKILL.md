# Verify the Browser Account Before You Act

## Name the intended account

- Write down the exact handle or account name, the bound email or phone hint and one public marker such as follower count or a known post before you open a login page.

- Check that marker against a public profile page when the account is public and stop when the marker does not match.

- Treat a saved password or a password manager entry as a credential for one account only and never assume it belongs to the account the user named.

## Keep one session for the whole task

- Choose one browser surface for the task and keep the sign in, draft and publish steps in that same surface.

- Record the browser task id or window you use and return to it instead of starting a second browser for the same account.

- Save a draft in the chosen surface and check that the draft is still there before you upload or publish again.

- When a session moves or is lost, check the account state in the new surface before you repeat a login or a publish step.

## Isolate a second account on the same site

- Treat one browser profile as holding one account per site unless the site has a proven account switcher that keeps both sessions. Signing up or signing in to a second account in a profile that holds a working primary account can log the primary account out, and some sites offer no way back without a fresh verification.

- Never register, sign in to or switch to a second account on a site in the profile that holds the primary account for that site. Do that work only in a separate browser profile, or not at all.

- Prove the isolation before any signup step. Create or select the separate profile, confirm it starts with no cookies or session for that site, record its profile id, and confirm the primary profile still shows the primary account logged in.

- Recheck the primary account on its authoritative profile page after the second account work, and stop and escalate at once if the primary session is gone instead of retrying logins against a rate limit.

- Check how saved logins are keyed before you generate or save a login for a second account. When the vault holds one login per domain, a new saved login for the same domain can replace the primary account login, so prefer a passwordless email code or provider sign in route for the second account in that case.

## Limit login attempts and protect the account

- Check the filled username or email against the intended account before you submit any saved login. A correct password under a wrong stored username fails and burns attempts, so stop and fix the stored username instead of resubmitting.

- Try a saved login at most twice for one account and then stop and report the exact error you saw.

- Use a QR sign in when the site offers it instead of repeating a rejected password.

- Wait for a rate limit or lockout to lift before you try again and do not switch browsers to bypass it.

- Never write a password, code or private key into a skill, a message or a file you create for the task.

## Confirm the account before you publish or submit

- Read back the logged in handle and the bound email hint on the account page and compare both with the intended account.

- Probe the session on an authoritative account page, such as the own profile page showing the handle, an edit profile control and a known follower marker. Never declare a session dead from home or explore page chrome, such as a log in button there, and never start a login on that basis alone.

- Show the exact caption, media and destination account for approval when the user has not already approved that exact version.

- Publish only from the verified session and then read the live post back to confirm the author, caption and public link.

- Report a saved draft, a scheduled post and a live post as different states and name any step you could not verify.

## Handle a blocked scheduled window

- Probe the session on the authoritative account page well before a scheduled publishing window, while there is still time to escalate, instead of discovering a dead session inside the window.

- When a site needs an action only the user can take, such as a verification selfie, a phone code or a provider sign in tap, stop firing identical windows and login attempts at the blocked account. Repeated attempts deepen rate limits and each failed window loses its queue silently.

- Hold the prepared items in a named catch up queue with their exact captions and media, escalate once with the single exact step the user must take and which account and agent it belongs to, and publish the queue in order as soon as access is verified back.

- Report a blocked window as zero published with the blocker named, never as scheduled or in progress.

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for checking account notices and messages in the right mailbox.

- [1Password](/opt/hatch/connectors/onepassword/CONNECTOR.md) for choosing a saved login for the verified account in the Muse browser.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [TikTok Studio](https://www.tiktok.com/tiktokstudio/) for uploading and checking TikTok posts. Carry the verified handle, exact caption and media file into `browser.browse` and verify the author and live link after publishing.

- [Instagram](https://www.instagram.com/) for checking the logged in profile when no connector can confirm it. Carry the intended handle into `browser.browse` and verify the profile marker before you act.

## Alternatives for better results

- Use an existing logged in session on the device browser when it already holds the intended account instead of signing in again.

- Use a connector that can read or publish for the account when one is connected instead of a browser login.

- Ask the user for a code or a QR scan once when mail and saved logins cannot reach the verified account.

