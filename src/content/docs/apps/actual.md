---
title: Actual Budget
description: "Tips and fixes for running Actual Budget on PikaPods: resetting a forgotten password and setting up OIDC sign-in with a custom domain."
---

Actual Budget is a local-first, open-source personal finance app for envelope-style budgeting, with optional sync across devices. Running [Actual Budget on PikaPods](https://www.pikapods.com/apps/actual)? These notes cover a few things worth knowing. For anything not covered here, see the [official Actual Budget docs](https://actualbudget.org/docs/).

New to Actual Budget? Start with our [Actual Budget tutorial](/tutorials/finance/actual-1-basics).

## Resetting a Forgotten Password

If you've forgotten your Actual Budget server password, you can set a new one from your pod's [Shell](/manage/shell):

1. Make sure the pod is running, then open *Troubleshooting > Shell* on your pod card.
2. Run the app's password reset script:

   ```sh
   node /app/src/scripts/reset-password.js
   ```

3. When asked, type the new password in the answer field below the output and press Enter, then type it again to confirm. The password shows as `*` in the output.
4. Wait for the `Password changed!` message, then log in to Actual Budget with the new password.

<img class="screenshot" src="/img/actual-reset-password-shell.png" alt="Pod Shell showing the reset-password script asking for the new password twice and confirming Password changed" width="1373" height="363" loading="lazy" />

Browsers and devices that are already logged in are signed out and need the new password. Your budget files are not affected.

:::note
This resets the server password only. If you also set an [end-to-end encryption](https://actualbudget.org/docs/getting-started/sync/#end-to-end-encryption) password for a budget file, that can't be recovered or reset this way.
:::

## OIDC Authentication with Custom Domains

When setting up OpenID Connect (OIDC) authentication with a [custom domain](/manage/custom-domains) in Actual Budget, follow these steps to ensure proper functionality:

1. **Configure Environment Variables**  
   First, set the required OIDC environment variables in your pod settings:

   - `ACTUAL_OPENID_SERVER_HOSTNAME`: Your Actual Server URL (e.g., `https://budget.example.com`)
   - Additional OIDC-related variables as specified in the [Actual Budget OAuth documentation](https://actualbudget.org/docs/experimental/oauth-auth/).

2. **Enable OIDC via UI**  
   After setting the environment variables, log in to your Actual Budget pod and enable OIDC through the [user interface](https://actualbudget.org/docs/experimental/oauth-auth/#configuring-openid-using-the-ui).

3. **Verify Custom Domain Configuration**  
   Ensure your custom domain is correctly configured in PikaPods with a CNAME record pointing to your PikaPods URL. Test the setup by attempting to log in via the custom domain. If you encounter a redirect error, double-check the `ACTUAL_OPENID_SERVER_HOSTNAME` value matches your custom domain exactly.

### Troubleshooting

- **Redirect Errors**: If OIDC works with the PikaPods URL but fails with the custom domain, verify that all OIDC-related environment variables are correctly set and that the custom domain is properly configured in both PikaPods and your DNS provider.
- **Mixed Configuration**: Avoid mixing UI and environment variable configurations. If issues persist, reset the OIDC settings and reconfigure them using only environment variables or only the UI, not both.

For further assistance, refer to the [Actual Budget Discord](https://discord.gg/8JfAXSgfRf) channel.
