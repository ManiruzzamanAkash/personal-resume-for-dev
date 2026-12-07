---
title: Laravel API versioning without breaking mobile and partner clients
slug: laravel-api-versioning-without-breaking-mobile-partner-clients
date: 2026-12-07
category: Laravel
excerpt: "Once a mobile app or partner integration depends on your Laravel API, a renamed field can break users you cannot reach. Here is how I decide what needs a new version, structure v1 and v2, and retire old versions on a schedule."
readTime: 11 min
tags: [laravel, api, api-versioning, rest-api, mobile, react-native, saas, backend]
---

# Laravel API versioning without breaking mobile and partner clients

> **In short**
> - **The problem:** a web front end updates the moment you deploy. A mobile app on a customer's phone, or a partner's nightly sync script, does not. Change a field name or a validation rule in your Laravel API and those clients break for weeks, often silently, and you cannot push them a fix.
> - **What I do about it:** I make most changes additive so they need no new version at all. When a change must break the contract, I put the version in the URL, keep one set of controllers and business logic, version only the request and response layer, and retire old versions with dates, headers and usage data.
> - **Who this is for:** Laravel teams with a React Native or native app in the stores, SaaS products with a public or partner API, and founders about to sign their first integration deal.

The failure usually starts with a good idea. Someone renames `customer_name` to a nested `customer.name` object because the new shape is cleaner. The web app is updated in the same pull request, tests pass, and the deploy goes out. An hour later the support inbox fills up: the mobile app shows blank order screens. Most users have not updated the app in months, and the version in the store still reads `customer_name`. Rolling back the API is now the only fix, and the cleaner shape waits another sprint.

The partner version is quieter and worse. A nightly order import starts failing on a newly required field, in someone else's logs. You find out when their account manager calls yours.

Earlier in my career I built Laravel APIs behind React Native apps for an internal HR, POS and ERP suite at Akij Group, and today I work on headless storefront APIs at SureCart that other code depends on. The rule I took from both is simple: once a client you do not control has shipped, your API response is a published contract, not an implementation detail.

## Most changes should not need a new version at all

Versioning is expensive, so the first job is to avoid it. I sort every API change into one of two buckets before writing code.

**Safe without a version:**

- Adding a new endpoint.
- Adding a new optional field to a response.
- Adding a new optional request parameter with a default that keeps the old behavior.
- Adding a new value to an enum, but only if clients were told from day one to tolerate unknown values.

**Breaking, needs a version:**

- Removing or renaming a field, or changing its type (a string id becoming an integer counts).
- Changing nesting or the shape of a list.
- Making an optional request field required, or tightening validation.
- Changing what a status code or error code means.
- Changing default sort order or pagination behavior that clients rely on.

The cheapest way to keep changes in the first bucket is to write the rule into your API docs on day one: clients must ignore fields they do not recognize and handle unknown enum values. A typed client that validates responses, like the one I described in [typed REST clients in TypeScript](/article/typed-rest-clients-typescript-wordpress-laravel-apis/), should be strict about fields it uses and relaxed about everything else.

## The version goes in the URL, because people debug with URLs

There are three common places to put a version: the path (`/api/v1/orders`), a custom header, or the `Accept` media type. Header and media-type versioning are cleaner on paper. I still default to the path.

The reason is operational. A path version shows up in access logs, error trackers, CDN rules and rate-limit dashboards with no extra work. A partner can paste a `curl` command into a ticket and you can see the version. Caches key on the URL by default, so there is no `Vary` header to forget. At 2 a.m., a version visible in every log line beats REST purity.

I use a major version only: `v1`, `v2`. Minor changes are additive by definition, so they do not need a number in the URL.

## In Laravel, a version is a route file, not a copied codebase

The mistake I see most often is copying `app/Http/Controllers/Api/V1` to `V2` and editing the copy. Within a year every bug fix has to be applied twice, and one copy gets forgotten.

I keep one set of business logic and version only the edges. In Laravel 11 and later, routes are wired up in `bootstrap/app.php`. The default `api:` route file gets the `/api` prefix and the `api` middleware group automatically. I keep that file as a small index that pulls in one file per version:

```php
// routes/api.php  (prefixed with /api by the framework)
use Illuminate\Support\Facades\Route;

Route::prefix('v1')->name('v1.')->group(base_path('routes/api/v1.php'));
Route::prefix('v2')->name('v2.')->group(base_path('routes/api/v2.php'));
```

Each version file lists the endpoints that exist in that version. They can point at the same controller or action class when nothing about the endpoint changed:

```php
// routes/api/v2.php
use App\Http\Controllers\Api\OrderController;

Route::middleware('auth:sanctum')->group(function () {
    Route::get('orders', [OrderController::class, 'index'])->name('orders.index');
    Route::get('orders/{order}', [OrderController::class, 'show'])->name('orders.show');
});
```

If you register version groups through the `then:` callback in `bootstrap/app.php` instead, remember those routes do not get the `api` middleware group for free. You have to add it yourself, and forgetting it is an easy way to ship an endpoint without the rate limiting you assumed it had.

## The resource class is where a version actually lives

If controllers are shared, something has to produce the different shapes. In Laravel that is the API resource layer. The controller loads the data once; the version decides how it is presented.

```php
// app/Http/Resources/V1/OrderResource.php
class OrderResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id'            => $this->id,
            'status'        => $this->status->value,
            // v1 contract: flat field, kept for older app builds
            'customer_name' => $this->customer?->name,
            'total'         => $this->total_cents / 100,
        ];
    }
}

// app/Http/Resources/V2/OrderResource.php
class OrderResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id'       => $this->id,
            'status'   => $this->status->value,
            'customer' => new CustomerResource($this->whenLoaded('customer')),
            'total'    => ['amount' => $this->total_cents, 'currency' => $this->currency],
        ];
    }
}
```

The controller picks the resource from the route name or a small resolver, so it stays one class. The database and domain model stay free to evolve; the V1 resource is a translation layer that maps today's model back to an old promise.

This is also why I never return Eloquent models straight from API controllers: a raw model's JSON changes whenever someone adds a column or a cast, so every migration becomes an unreviewed contract change.

## Request validation breaks clients too

Response shapes get all the attention, but tightening input is just as breaking. If v2 requires `shipping_address.country` and v1 never sent it, the old app's checkout now fails with a 422.

I keep a Form Request per version for any endpoint whose input changed, and where possible the v1 request fills in the gap before the shared action runs. A v1 order request can default the country from the account's settings, then hand the same validated data object to the same `CreateOrder` action that v2 uses. Business rules stay in one place; only the translation differs. The same split works for authorization, which I covered in [Laravel policies, gates and form requests](/article/laravel-policies-gates-form-requests-i-trust-before-secret-ifs/).

## Mobile apps need a minimum-version floor, not just an API version

An API version tells you which contract a client speaks. It does not tell you which build of the app is calling. For mobile I add a second mechanism: every request sends the app's own version and platform in headers, and the API can refuse builds that are too old.

```php
// app/Http/Middleware/EnsureSupportedAppVersion.php
public function handle(Request $request, Closure $next): Response
{
    $platform = $request->header('X-App-Platform');   // 'ios' | 'android'
    $version  = $request->header('X-App-Version');    // '3.4.1'
    $minimum  = config("api.min_app_version.$platform");

    if ($platform && $version && $minimum && version_compare($version, $minimum, '<')) {
        return response()->json([
            'code'    => 'app_update_required',
            'message' => 'Please update the app to continue.',
        ], 426);
    }

    return $next($request);
}
```

The status code matters less than the contract. What matters is that the very first release of the app already knows how to handle `app_update_required` by showing an "update from the store" screen. If you add this in version 3 of the app, every build before it will just show a generic error. This floor is your emergency brake: when an old build has a security bug or a contract you cannot keep, you raise the minimum in config and the old builds ask users to update instead of failing in strange ways.

## Retiring a version is a process with dates, headers and usage data

Old versions do not retire themselves. Without a process, `v1` lives forever, and every new feature has to consider it. I treat a sunset like a small project with four parts.

**1. Announce it in the response.** There are standard headers for this. `Deprecation` (RFC 9745, published in 2025) says a resource is or will be deprecated, as a Unix timestamp like `@1767225599`. `Sunset` (RFC 8594) gives the date it is expected to stop responding, as an HTTP date. A `Link` header with `rel="deprecation"` points to human-readable docs. The sunset date must not be earlier than the deprecation date.

```php
// app/Http/Middleware/DeprecatedApiVersion.php
public function handle(Request $request, Closure $next, string $deprecatedAt, string $sunsetAt): Response
{
    $response = $next($request);

    $response->headers->set('Deprecation', '@'.Carbon::parse($deprecatedAt)->timestamp);
    $response->headers->set('Sunset', Carbon::parse($sunsetAt)->toRfc7231String());
    $response->headers->set('Link', '<'.config('api.v1_migration_guide').'>; rel="deprecation"; type="text/html"');

    // your own counter: one row per version, token and day
    ApiVersionUsage::record('v1', $request->user()?->currentAccessToken()?->id);

    return $response;
}
```

Attach it to the whole v1 group, with the dates as middleware parameters, and every v1 response carries the notice.

**2. Measure who is still calling.** The usage record in that middleware is the most important line. Headers only help clients who read them; most do not. A daily count of v1 requests per token or per app build tells you exactly which partners to email and whether the app's minimum version floor needs raising.

**3. Talk to people.** Email the owners of tokens still on v1 with the guide and the date. For mobile, raise the minimum app version once few enough users are on old builds.

**4. Turn it off gradually.** Before the final date, return the real error for a short window, then restore service, so anyone who missed every email finds out in time. Then delete the v1 routes, resources and Form Requests in one pull request.

## Contract tests keep old versions honest

The risk with shared controllers is that a change meant for v2 quietly alters v1. I guard against that with feature tests that pin each version's shape:

```php
public function test_v1_order_shape_is_stable(): void
{
    $order = Order::factory()->for(Customer::factory())->create();

    $this->actingAs($order->customer->user, 'sanctum')
        ->getJson("/api/v1/orders/{$order->id}")
        ->assertOk()
        ->assertJsonStructure(['data' => ['id', 'status', 'customer_name', 'total']])
        ->assertJsonMissingPath('data.customer');
}
```

These tests are cheap, read like documentation, and fail on exactly the change that would have broken an old app. Diffing a per-version OpenAPI spec in CI is a good second layer.

## When not to version, and where this approach costs you

- **If you control every client, do not version.** An internal API used only by your own web app, deployed together, can change freely. Adding `v1` "just in case" is fine; maintaining a `v2` you do not need is not.
- **Every live version is a tax.** Each one is more tests, more docs and one more thing to consider in every change. I aim to keep at most two live versions, the current one and the one being retired.
- **Resource translation has limits.** If v2 changes the meaning of the data, not just its shape (for example, orders become split into multiple shipments), a V1 resource may not be able to fake the old view honestly. Then the right move is a longer overlap and direct conversations with clients, not a clever adapter.
- **Path versions are coarse.** Bumping the whole API to v2 because one endpoint changed forces every client to review everything. For a single endpoint, adding a new route alongside the old one, such as `orders/{order}/summary`, is often kinder than a new major version.

The same thinking applies to WordPress REST namespaces, which I covered in [WordPress REST API routes I trust in production](/article/wordpress-rest-api-routes-i-trust-in-production/).

## What I check on a project like this

1. Is there a written rule that clients must ignore unknown fields and tolerate unknown enum values?
2. Does every API controller return a resource class, never a raw Eloquent model?
3. Are business rules in shared actions, with only routes, resources and Form Requests per version?
4. Does the mobile app send its version and platform, and does its first release already handle an "update required" response?
5. Is there a configurable minimum app version per platform that can be raised without a deploy?
6. Do deprecated versions send `Deprecation`, `Sunset` and a `Link` to a migration guide?
7. Is usage of each version recorded per token or per app build, so you know who to contact?
8. Does each live version have contract tests that pin its response shape?

Versioning is not mainly a routing problem; Laravel makes the routing easy. It is a promise-keeping problem. Make most changes additive, keep one codebase with a thin translation layer per version, give mobile apps an emergency brake from their first release, and retire old versions with dates and data instead of hope. Teams that do this can still improve their API every sprint without the support inbox lighting up after a deploy.
