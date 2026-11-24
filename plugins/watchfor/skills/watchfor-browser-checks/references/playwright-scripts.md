# Writing a browser-check script

## Rules of the runtime

- One file, TypeScript or JavaScript, up to 64 KB and 10 tests. Tests in a
  file run one after another (one worker).
- Imports: `@playwright/test`, `otpauth` (TOTP codes for 2FA logins),
  `@faker-js/faker`, Node built-ins (`node:crypto`, `node:path`, …). Not
  available: `child_process`, `cluster`, `worker_threads`, `net`, `dgram`,
  `http2`, `inspector`, `vm`. No `npm install`; imports from URLs or
  relative paths are refused - paste helpers into the file.
- Chromium only, headless. Defaults: action timeout 15 s, navigation 30 s,
  `expect` 5 s; the test timeout is the check's `timeoutSeconds`.
- Runtime `2026.09` = Playwright 1.63.0 with its Chromium. A check stays on
  its runtime; new runtimes are opt-in after a passing test run.

## Style that keeps checks reliable

- One `test()` per journey, one `test.step()` per step a person would name
  ("Open login", "Sign in", "See orders") - the step name is what the
  failure report shows.
- `page.getByRole`, `getByLabel`, `getByText` locators and web-first
  assertions (`await expect(locator).toBeVisible()`); no fixed
  `waitForTimeout`.
- Assert the outcome (an order number, the account name), not just that a
  page loaded.
- `process.env.TARGET_URL` is always the check's own target; other values
  come from organization variables and secrets as `process.env.NAME`.
  Secrets are masked in logs, traces and screenshots.
- Don't make purchases or irreversible changes on production; use a test
  account and stop before the payment step unless the user has a sandbox.

## Example

`YOUR_LOGIN_EMAIL` and `YOUR_LOGIN_PASSWORD` stand for the names of two
organization secrets (Settings → Variables & secrets); use the names the
user created.

```ts
import { test, expect } from '@playwright/test';

test('customer can sign in and see orders', async ({ page }) => {
  await test.step('Open login', async () => {
    await page.goto(`${process.env.TARGET_URL}/login`);
    await expect(page.getByRole('heading', { name: 'Sign in' })).toBeVisible();
  });

  await test.step('Sign in', async () => {
    await page.getByLabel('Email').fill(process.env.YOUR_LOGIN_EMAIL!);
    await page.getByLabel('Password').fill(process.env.YOUR_LOGIN_PASSWORD!);
    await page.getByRole('button', { name: 'Sign in' }).click();
  });

  await test.step('See orders', async () => {
    await page.getByRole('link', { name: 'Orders' }).click();
    await expect(page.getByRole('table')).toBeVisible();
  });
});
```

With 2FA, store the TOTP seed as a secret and generate the code:

```ts
import * as OTPAuth from 'otpauth';
const totp = new OTPAuth.TOTP({ secret: process.env.YOUR_TOTP_SEED! });
await page.getByLabel('Code').fill(totp.generate());
```

More patterns: <https://watchfor.io/docs/monitors/browser-checks/recipes> ·
troubleshooting: <https://watchfor.io/docs/monitors/browser-checks/troubleshooting>
