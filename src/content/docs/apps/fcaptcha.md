---
title: FCaptcha
description: "Tips and fixes for running FCaptcha on PikaPods: checking your pod, setting environment variables, adding the widget and verifying tokens."
---

FCaptcha is an open-source CAPTCHA from WebDecoy for detecting bots, vision AI agents and browser automation. It works like Cloudflare Turnstile or reCAPTCHA v2. This page covers common tasks for [FCaptcha](https://www.pikapods.com/apps/fcaptcha) pods hosted on PikaPods. For full details, see the [official FCaptcha docs](https://docs.webdecoy.com/fcaptcha/) and the [GitHub repository](https://github.com/webdecoy/fcaptcha).

## Check Your Pod

FCaptcha has no homepage, so opening your pod URL shows a `404` error. This is expected. To confirm the pod is running:

1. Open `https://your-pod.pikapod.net/ready`. It should return `{"status":"ok"}`.
2. Open `https://your-pod.pikapod.net/demo/` and tick the checkbox to try the widget.

## Configure Environment Variables

Open *⚙️ Edit Pod Settings* > *Env Vars*. PikaPods sets the token signing key for you when the pod is created, so you only need to set the following:

| Variable | Purpose | If Left Empty |
| --- | --- | --- |
| `FCAPTCHA_VERIFY_SECRET` | The secret your backend sends when verifying tokens | Required |
| `FCAPTCHA_ALLOWED_HOSTNAMES` | The domains allowed to use your pod, such as `example.com` | Any site can use your pod |
| `FCAPTCHA_SITE_KEYS` | The site keys you accept, such as `signup` or `comments` | Any key is accepted |
| `FCAPTCHA_LOG_VERDICTS` | Turns on privacy-safe logging of each pass or fail decision, useful while testing | Logging stays off |

Set `FCAPTCHA_VERIFY_SECRET` before you start, because you need it for every verification request. Generate one with:

```bash
openssl rand -hex 32
```

:::caution
Keep the verify secret in your backend only, never in browser code. If it leaks, set a new value and click **Apply**.
:::

## Add the Widget to Your Site

Site keys are public names you choose for each form. You don't need to generate them. Add the widget inside your form and load the script from your pod:

```html
<form method="post" action="/signup">
  <div data-fcaptcha="signup" data-endpoint="https://your-pod.pikapod.net"></div>
  <button type="submit">Submit</button>
</form>
<script src="https://your-pod.pikapod.net/fcaptcha.js"></script>
```

After the visitor passes the check, the widget adds a hidden `fcaptcha_token` field to the form.

## Use Invisible Mode

Invisible mode scores visitors in the background without showing a checkbox. Set your pod URL once, then request a token when the visitor submits the form:

```html
<form id="signup-form" method="post" action="/signup">
  <input type="email" name="email" required>
  <input type="hidden" name="fcaptcha_token">
  <button type="submit">Sign up</button>
</form>

<script src="https://your-pod.pikapod.net/fcaptcha.js"></script>
<script>
  FCaptcha.configure({ serverUrl: 'https://your-pod.pikapod.net' });

  const form = document.getElementById('signup-form');
  form.addEventListener('submit', async (e) => {
    e.preventDefault();
    const result = await FCaptcha.execute('signup', { action: 'signup' });
    if (result.success && result.token) {
      form.fcaptcha_token.value = result.token;
      form.submit();
    }
  });
</script>
```

The token is tied to the `action` you pass, so your backend should check that the `action` in the verify response matches the form.

To protect every form on a page automatically instead, use:

```js
FCaptcha.invisible({ siteKey: 'signup', autoScore: true });
```

## Verify Tokens

Your backend must verify each token before it accepts the form. Tokens expire after five minutes and work only once.

```bash
curl -H 'Content-Type: application/json' -d '{"token":"TOKEN_FROM_FORM","secret":"YOUR_VERIFY_SECRET"}' https://your-pod.pikapod.net/api/token/verify
```

Replace the placeholder values with your own. Accept the form only if the response has `"valid": true` and the `site_key`, `hostname` and `action` match your form and domain. Keep the command on one line. A line break inside the token returns an `Invalid request body` error.

## Switch From Turnstile or reCAPTCHA

Existing integrations can keep their verification code. Change the verify URL to the matching path on your pod and use your `FCAPTCHA_VERIFY_SECRET` as the secret. On the page with your form, load the matching script from your pod.

| Service | Script | Verify URL |
| --- | --- | --- |
| Turnstile | `https://your-pod.pikapod.net/turnstile/v0/api.js` | `https://your-pod.pikapod.net/turnstile/v0/siteverify` |
| reCAPTCHA | `https://your-pod.pikapod.net/recaptcha/api.js` | `https://your-pod.pikapod.net/recaptcha/api/siteverify` |

:::note
If your code checks the `score`, use the path for the service you are replacing. On the Turnstile path a lower score means more likely human, while the reCAPTCHA path follows reCAPTCHA v3, where higher means more likely human.
:::
