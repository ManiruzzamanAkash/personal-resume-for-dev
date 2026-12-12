---
title: "Laravel Sanctum mobile tokens: abilities, expiry and revocation"
slug: laravel-sanctum-mobile-tokens-abilities-expiry-revocation
date: 2026-12-12
category: Laravel
excerpt: "By default a Sanctum token never expires and can do anything its user can. Here is how I issue mobile app tokens per device, scope them with abilities, give them a lifetime, and revoke them on logout, password change and lost phones."
readTime: 10 min
tags: [laravel, sanctum, authentication, api, mobile, react-native, security, saas]
---

# Laravel Sanctum mobile tokens: abilities, expiry and revocation

> **In short**
> - **The problem:** a mobile app's login token is a password that lives on a phone. With Sanctum's defaults it never expires, can do everything the user can, and survives a password change. A lost phone or a leaked token means someone else has the account until a developer deletes a database row by hand.
> - **What I do about it:** I issue one named token per device, give it a small set of abilities, set an expiry the app knows how to renew, and wire revocation into logout, password changes and a "signed-in devices" screen.
> - **Who this is for:** Laravel teams shipping a React Native or native app, and founders about to put their first mobile app in the stores.

The usual setup looks fine on launch day. The login endpoint from the docs checks the email and password, calls `createToken()`, and returns the plain-text token. The app stores it and sends it as a `Bearer` header. Everything works.

The problems arrive months later, one support ticket at a time. A user changes their password after a phone is stolen, and the thief's copy of the app keeps working. Someone logs in on a new phone and the old token, now on a phone that was sold, is still valid. A user has logged in forty times during testing and has forty live tokens. Nobody can answer the simple question "which devices can reach this account right now?"

None of this is a Sanctum bug. Sanctum gives you a small, honest token system and leaves the policy to you. Earlier in my career I designed the JWT auth and role/permission layer behind the React Native apps of an HR, POS and ERP suite at Akij Group, and the lesson carries over to any token system: the code that issues a token is the easy part. The lifecycle around it is the product.

## A Sanctum token is a password with no expiry unless you set one

Sanctum stores API tokens in the `personal_access_tokens` table, hashed with SHA-256, and authenticates requests that send the token in the `Authorization` header. Three defaults matter for mobile:

- **Tokens never expire by default.** The `expiration` option in `config/sanctum.php` is `null` until you change it.
- **Tokens get every ability.** If you don't pass abilities to `createToken()`, the token gets `['*']`.
- **Nothing revokes them automatically.** Logging out, changing a password, or resetting it does not touch existing tokens unless your code deletes them.

That is a reasonable default for a personal access token a developer creates by hand in account settings. It is the wrong default for a token sitting in an app on a phone that can be lost, sold or backed up to the wrong place.

## Issue one named token per device, not one per login

The first fix is structural: a device should hold one token, and logging in again on the same device should replace it, not add another. I add a `device_id` column to `personal_access_tokens`. The app generates a random ID on first launch and keeps it in secure storage, so a reinstall gets a fresh identity.

```php
// routes/api/v1.php
Route::post('auth/token', function (Request $request) {
    $data = $request->validate([
        'email'       => ['required', 'email'],
        'password'    => ['required'],
        'device_id'   => ['required', 'string', 'max:64'],
        'device_name' => ['required', 'string', 'max:100'], // "Rahim's Pixel 9"
    ]);

    $user = User::where('email', $data['email'])->first();

    if (! $user || ! Hash::check($data['password'], $user->password)) {
        throw ValidationException::withMessages([
            'email' => ['The provided credentials are incorrect.'],
        ]);
    }

    // One device, one token: replace whatever this device had before.
    $user->tokens()->where('device_id', $data['device_id'])->delete();

    $token = $user->createToken(
        $data['device_name'],
        MobileAbilities::for($user),
        now()->addDays(30),
    );

    $token->accessToken->forceFill(['device_id' => $data['device_id']])->save();

    return [
        'token'      => $token->plainTextToken,
        'expires_at' => $token->accessToken->expires_at,
    ];
})->middleware('throttle:6,1');
```

Three details in that snippet carry most of the value. The device name is something a human recognizes, so it can be shown on a "signed-in devices" screen later. The third argument to `createToken()` sets a per-token expiry. And the endpoint is rate-limited, because a login route that issues long-lived credentials is the first thing a credential-stuffing script finds.

While you're in `config/sanctum.php`, set `token_prefix` (via `SANCTUM_TOKEN_PREFIX`). Sanctum adds the prefix to new tokens so secret-scanning tools can spot one that gets pasted into a repository or a ticket.

## Abilities describe what the client is, not who the user is

Sanctum abilities work like OAuth scopes: strings attached to a token, checked with `tokenCan()` or route middleware. The mistake I see most often is trying to make them do the job of roles and permissions, with abilities like `orders.delete-any` generated from the user's role at login. Then a role change doesn't take effect until the user logs in again, and two systems disagree about what the user may do.

I keep the two questions separate:

- **Policies answer "may this user do this?"** That stays in Laravel's policies and gates, which I wrote about in [Laravel policies, gates and form requests](/article/laravel-policies-gates-form-requests-i-trust-before-secret-ifs/).
- **Abilities answer "is this kind of client allowed to try?"** A mobile app token might get `orders.read`, `orders.create` and `profile.update`, but never `billing.manage` or `users.impersonate`, even for an admin, because those flows only exist in the web app.

A small vocabulary is enough. To use the route middleware, register the aliases in `bootstrap/app.php`:

```php
use Laravel\Sanctum\Http\Middleware\CheckAbilities;
use Laravel\Sanctum\Http\Middleware\CheckForAnyAbility;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->alias([
        'abilities' => CheckAbilities::class,   // token needs all listed
        'ability'   => CheckForAnyAbility::class, // token needs at least one
    ]);
})
```

```php
Route::middleware(['auth:sanctum', 'abilities:orders.create'])
    ->post('orders', [OrderController::class, 'store']);
```

One trap if the same routes also serve your own web front end through Sanctum's cookie-based SPA authentication: for those session requests, `tokenCan()` always returns `true`. The docs call this out deliberately, so policies can call `tokenCan()` without caring where a request came from. It means abilities restrict API tokens only. Your policies must still check the user.

## Expiry only works if the app knows how to renew

Setting an expiry is one line. Making it not log users out every month is the real work, because Sanctum has no refresh tokens. There are two ways to set a lifetime:

- **Globally:** `expiration` in `config/sanctum.php`, in minutes, counted from when the token was created.
- **Per token:** the `expires_at` argument to `createToken()`, as in the login route above.

Sanctum checks both, so if you set both the shorter one wins. I prefer per-token expiry for mobile, because it lets web-issued personal access tokens and mobile tokens have different lifetimes.

For renewal I add a small rotation endpoint. When the app opens and its token is within a few days of expiry, it swaps the current token for a fresh one:

```php
Route::post('auth/token/rotate', function (Request $request) {
    $current = $request->user()->currentAccessToken();

    $fresh = $request->user()->createToken(
        $current->name,
        $current->abilities,
        now()->addDays(30),
    );
    $fresh->accessToken->forceFill(['device_id' => $current->device_id])->save();

    $current->delete();

    return [
        'token'      => $fresh->plainTextToken,
        'expires_at' => $fresh->accessToken->expires_at,
    ];
})->middleware('auth:sanctum');
```

The app must store the new token before it forgets the old one, and treat a `401` from any endpoint as "show the login screen", not as a generic error. That second rule belongs in the app's first release, for the same reason the minimum-version check in [Laravel API versioning without breaking mobile clients](/article/laravel-api-versioning-without-breaking-mobile-partner-clients/) does: you cannot patch old builds later.

Expired rows stay in the table until you remove them. Sanctum ships a command for that, which I schedule daily:

```php
// routes/console.php
Schedule::command('sanctum:prune-expired --hours=24')->daily();
```

## Revocation has to cover logout, password changes and lost phones

Revoking a Sanctum token means deleting its row. The question is which rows, and when. I wire up four cases:

1. **Logout on this device:** delete the current token with `$request->user()->currentAccessToken()->delete()`.
2. **Password change:** delete every other token, keep the one making the request. `$user->tokens()->whereKeyNot($current->id)->delete()`.
3. **Password reset by email:** delete all tokens. The person resetting may not be holding any of the devices.
4. **"Signed-in devices" screen:** list tokens with their name, `last_used_at` and creation date, each with a revoke button. Sanctum keeps `last_used_at` up to date as tokens are used, which is what makes this screen useful.

Case 4 is the one teams skip, and it's the one support needs most. When a user says "my phone was stolen", the answer should be a button the user can press, not a database query a developer runs.

For staff-facing apps, add an admin version: when an employee leaves, `$user->tokens()->delete()` belongs in the offboarding action next to disabling the account.

## The token belongs in the phone's secure storage

The server side can be perfect and still leak through the client. A token in unencrypted app storage (on React Native, `AsyncStorage` is not encrypted) can end up in device backups or be read on a rooted phone. I keep tokens in the platform's secure storage: the Keychain on iOS and Keystore-backed storage on Android. On React Native that means a secure-storage library rather than `AsyncStorage`.

Two smaller rules: never log the `Authorization` header in the app or in your API's request logging, and never put a token in a URL, where it ends up in proxy logs and analytics.

## Test the edges, not just the happy path

`Sanctum::actingAs()` makes ability tests cheap, so I write the ones that prove a boundary holds:

```php
public function test_mobile_token_cannot_manage_billing(): void
{
    Sanctum::actingAs(User::factory()->admin()->create(), ['orders.read', 'orders.create']);

    $this->postJson('/api/v1/billing/plan', ['plan' => 'pro'])->assertForbidden();
}

public function test_password_change_revokes_other_devices(): void
{
    $user  = User::factory()->create();
    $other = $user->createToken('Old phone')->accessToken;
    $this->withToken($user->createToken('This phone')->plainTextToken);

    $this->putJson('/api/v1/profile/password', [/* ... */])->assertOk();

    $this->assertModelMissing($other);
}
```

I also add one test that an expired token gets a `401`, because that is the behavior the app's renewal logic depends on.

## When Sanctum is the wrong tool for mobile auth

- **Third parties need access on a user's behalf.** If partners build apps that act for your users, you need OAuth consent screens and client credentials. That is Laravel Passport or a hosted identity provider, not Sanctum.
- **You need short-lived access tokens with refresh tokens.** If security review demands, say, 15-minute access tokens, rotating Sanctum tokens that often turns into a homegrown OAuth. Use a system built for it.
- **Login lives in a company SSO.** If staff sign in through an identity provider, let it issue tokens and have Laravel validate them, rather than minting a second credential.
- **Every request costs a database lookup.** Sanctum finds the token row on each request and updates `last_used_at`. For most apps that's nothing. At high request volumes, measure it before assuming it's free.
- **Rotation without a cap is a sliding session.** A stolen token that is rotated on time stays valid forever. If that matters for your app, store the original login time on the token and refuse to rotate after an absolute limit.

## What I check on a project like this

1. Does each device hold exactly one token, replaced on re-login, with a name a user would recognize?
2. Are tokens issued with an explicit, small list of abilities instead of the default `*`?
3. Do policies still check the user, so abilities never stand in for permissions?
4. Do mobile tokens expire, and does the app rotate them before expiry and handle `401` by returning to login?
5. Is `sanctum:prune-expired` scheduled?
6. Do logout, password change, password reset and staff offboarding each delete the right tokens?
7. Can a user see and revoke their signed-in devices without contacting support?
8. Is the token kept in Keychain or Keystore-backed storage, and kept out of logs and URLs?

Sanctum is a good fit for a first-party mobile app because it stays small, but small means the policy is yours to write. Give each device one named token, keep abilities about the client and permissions about the user, set a lifetime the app knows how to renew, and make revocation a button rather than a query. Do that before the first release, and a stolen phone becomes a two-minute support reply instead of an incident.
