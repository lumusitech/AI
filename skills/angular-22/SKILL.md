---
name: angular-22
description: 'Angular 22+ modern architecture: default zoneless change detection, implicit standalone/OnPush, SSR and incremental hydration, Signals-first state, Signal Forms, control flow, LinkedSignal, resources and httpResource. Use when the app targets Angular 22+ or uses cutting-edge reactivity and async resources.'
version: 22.3.0
last_updated: 2026-12-31
---

# Angular 22+ Engineering Guide

Modern Angular 22+ application patterns verified against the official documentation (`angular.dev`, Angular 22.3, Angular CLI v22). Always check `context7` when unsure: APIs from older versions (v17–v20) are often obsolete.

## Stable in v22+, no experimental wrappers needed

- **Signal Forms**, **Angular Aria** and **Asynchronous Reactivity** (`resource()`, `httpResource()`, `rxResource()`) graduated to stable in v22.0. Import and use them directly.
- **Zoneless** is the default since v21; **standalone** is implicit since v19 and **OnPush** is the default in v22.
- **Incremental hydration + event replay** are enabled by default through `provideClientHydration()`.
- **`@Service()`**, **`injectAsync()`** and **`withViewTransitions()`** (stable since v22.3) are ready to use.
- Still experimental / developer preview (do not enable by default): `@boundary` template error boundaries, router error boundaries (`withErrorBoundaries()` / `errorComponent`, developer preview since v22.3), `withExperimentalPlatformNavigation()`, `withExperimentalAutoCleanupInjectors()`, WebMCP.
- Deprecated or removed in v22: `provideExperimentalZonelessChangeDetection()` (removed/renamed), `withIncrementalHydration()` (deprecated), `withFetch()` (deprecated — Fetch is the default), `reportProgress` (use `reportUploadProgress`/`reportDownloadProgress`), `HttpClient.jsonp`, and the Webpack-based builders (`@angular-devkit/build-angular`, `@ngtools/webpack`).

## Core Architectural Rules

### 1. Zoneless is the default (v21+)
Angular v21+ runs zoneless by default. Do **not** add any change detection provider and do **not** import `zone.js`:

```typescript
import { bootstrapApplication } from '@angular/platform-browser';
import { appConfig } from './app/app.config';
import { App } from './app/app';

bootstrapApplication(App, appConfig)
  .catch((err) => console.error(err));
```

```typescript
// app.config.ts — no change detection provider needed
import { ApplicationConfig, provideBrowserGlobalErrorListeners } from '@angular/core';
import { provideRouter } from '@angular/router';
import { provideHttpClient } from '@angular/common/http';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    provideRouter(routes),
    provideHttpClient(),
  ],
};
```

- `provideExperimentalZonelessChangeDetection()` (v18–v20 experimental) is obsolete and removed/renamed; never use it.
- `provideZonelessChangeDetection()` still exists (stable since v20.2) but is unnecessary on v21+.
- Never use `provideZoneChangeDetection()` — it overrides the zoneless default.
- Ensure `angular.json` has no `zone.js` entry in `polyfills` (build or test) and `zone.js` is not in `package.json`.

### 2. SSR and hydration
New apps must be created with SSR enabled (`ng new --ssr`); SSR is required from the start if the app may need it later.

- Server entry uses `@angular/ssr/node` (`AngularNodeAppEngine`, `writeResponseToNodeResponse`, `createNodeRequestHandler`) with Express and `outputMode: "server"`.
- Enable hydration with `provideClientHydration()` (already wired by `ng new --ssr` / `ng add @angular/ssr`):

```typescript
import { bootstrapApplication, provideClientHydration } from '@angular/platform-browser';
import { provideHttpClient } from '@angular/common/http';

bootstrapApplication(App, {
  providers: [
    provideHttpClient(), // Fetch backend is the default in v22
    provideClientHydration(),
  ],
});
```

- In v22, **incremental hydration and event replay are enabled by default** with `provideClientHydration()`. Never pass `withIncrementalHydration()` (deprecated since v22.0); `withEventReplay()` is implied.
- To opt out of incremental hydration, use `provideClientHydration(withNoIncrementalHydration())`. If you still want event replay after opting out, add `withEventReplay()` explicitly.
- `withFetch()` is deprecated in v22 and can simply be removed (Fetch is the default). Use `withXhr()` only when you need the XHR backend (for example, upload progress reports).
- Guard browser-only APIs (`window`, `document`, `localStorage`, IndexedDB, camera, service worker) for SSR:
  - inject `DOCUMENT` instead of touching `document` directly;
  - use `afterNextRender()` / `afterRenderEffect()` for browser-only side effects;
  - use `isPlatformBrowser(inject(PLATFORM_ID))` when branching.
- Inject `HttpClient`/`httpResource` only through Angular DI so SSR data transfer works.

### 3. Standalone and OnPush are implicit (v22+)
- Components, directives and pipes are standalone by default (v19+): **do not write `standalone: true`**.
- `ChangeDetectionStrategy.OnPush` is the default in v22+: **do not declare `changeDetection`** unless there is a specific reason.
- `ChangeDetectionStrategy.Default` was renamed to `ChangeDetectionStrategy.Eager` in v22; use `Eager` only when you explicitly need the old behavior.

```typescript
@Component({
  selector: 'app-counter',
  template: `<button (click)="value.set(value() + 1)">Count: {{ value() }}</button>`,
})
export class CounterComponent {
  value = model<number>(0); // creates both value input and valueChange output
  label = input<string>('Default Label');
}
```

- Use signal queries (`viewChild()`, `viewChildren()`, `contentChild()`, `contentChildren()`) instead of `@ViewChild`/`@ContentChild`.

### 4. Signals-first state management
- Prefer `signal()`, `computed()` and `linkedSignal()` over RxJS `BehaviorSubject` for local/derived state.
- Use `linkedSignal()` to reset or derive state when a source signal changes; pass explicit generics when using `previous`:

```typescript
import { signal, computed, linkedSignal } from '@angular/core';

const selectedCategoryId = signal<string>('cat-1');

const selectedItemId = linkedSignal<string, string>({
  source: selectedCategoryId,
  computation: (categoryId, previous) => {
    // preserve previous selection if still valid, otherwise pick a default
    return previous?.value ?? defaultItemIdForCategory(categoryId);
  },
});
```

### 5. Async data: `httpResource`, `resource` and `rxResource`
`resource()`, `httpResource()` and `rxResource()` are stable since v22.0 — use them directly, no experimental providers or flags.

For HTTP reads use `httpResource()` (reactive, integrates with `HttpClient`, interceptors and SSR transfer cache):

```typescript
import { httpResource } from '@angular/common/http';

@Component({
  selector: 'app-user-profile',
  template: `
    @if (user.isLoading()) {
      <app-spinner />
    } @else if (user.hasValue()) {
      <h2>{{ user.value().name }}</h2>
    } @else if (user.error()) {
      <p>Error loading user</p>
    }
  `,
})
export class UserProfileComponent {
  userId = input.required<string>();
  user = httpResource<User>(() => `/api/users/${this.userId()}`);
}
```

For non-HTTP async work use `resource()` with `params` + `loader` (the `request` option from older versions is obsolete):

```typescript
import { resource } from '@angular/core';

userResource = resource({
  params: () => ({ id: this.userId() }),
  loader: async ({ params, abortSignal }) => {
    const res = await fetch(`/api/users/${params.id}`, { signal: abortSignal });
    return (await res.json()) as User;
  },
});
```

- Use `rxResource()` when the request is backed by an RxJS `Observable`; use `resource({ stream: ... })` for streaming values.
- Resource signals: `.value()`, `.hasValue()`, `.isLoading()`, `.error()`, `.status()`, `.reload()`. `httpResource` also exposes `.headers()`, `.statusCode()` and `.progress()`.

### 6. Signal Forms (stable in v22)
For new forms prefer Signal Forms over reactive/template-driven forms. Import from `@angular/forms/signals`:

```typescript
import { Component, signal } from '@angular/core';
import { form, FormField, FormRoot, required, email } from '@angular/forms/signals';

@Component({
  selector: 'app-registration',
  imports: [FormField, FormRoot],
  template: `
    <form [formRoot]="registrationForm">
      <input type="email" [formField]="registrationForm.email" />
      @if (registrationForm.email().invalid() && registrationForm.email().touched()) {
        @for (error of registrationForm.email().errors(); track error) {
          <p>{{ error.message }}</p>
        }
      }
      <button type="submit">Send</button>
    </form>
  `,
})
export class RegistrationComponent {
  registrationModel = signal({ email: '' });

  registrationForm = form(this.registrationModel, (schemaPath) => {
    required(schemaPath.email, { message: 'Email is required' });
    email(schemaPath.email, { message: 'Enter a valid email address' });
  });
}
```

- Field state signals: `value()`, `valid()`, `invalid()`, `errors()`, `pending()`, `touched()`, `dirty()`, `disabled()`, `hidden()`, `readonly()`.
- `FormRoot` sets `novalidate`, prevents default submission and runs the `submit()` lifecycle; configure `submission: { action }` on `form()` and read `form().submitting()` to disable buttons.
- Validation rules live in the schema (`required`, `email`, `min`, `max`, `minLength`, `maxLength`, `pattern`, plus async validation); Angular runs them, not native browser validation.

### 7. Dependency injection: `@Service` and `injectAsync` (stable in v22)
- `@Service()` is the modern shorthand for `@Injectable({ providedIn: 'root' })`:
  - supports `inject()` only (no constructor DI);
  - options: `factory` (replaces `useClass`/`useValue`/`useExisting`/`useFactory`) and `autoProvided: false` (provide manually in `providers`).
  - Keep `@Injectable` when you need constructor DI, non-root scopes (`providedIn: 'platform'`), or advanced provider configurations.
- `injectAsync()` lazy-loads an auto-provided service and code-splits it into a separate chunk:

```typescript
import { Component, injectAsync, onIdle } from '@angular/core';

@Component({ selector: 'app-report', template: `<button (click)="export()">Export</button>` })
export class Report {
  private exporter = injectAsync(() => import('./report-exporter'), { prefetch: onIdle });

  async export() {
    const exporter = await this.exporter();
    exporter.export();
  }
}
```

### 8. Modern control flow and template rules
Use native blocks (`@if`, `@for` with `track`, `@empty`, `@switch`) instead of `*ngIf`/`*ngFor`/`NgSwitch`.

- v22 additions: multiple consecutive `@case` labels share a block, exhaustive `@switch` with `@default never;` (narrowing works on variables — assign a signal with `@let` first), spread/rest syntax in template expressions, arrow functions in templates (keep them short), and HTML comments inside elements.
- `@boundary` error boundaries are still **developer preview** in v22; do not rely on them as a stable API without explicit need.
- Put host bindings/listeners in the `host` object of the decorator — do not use `@HostBinding`/`@HostListener`.
- Use `NgOptimizedImage` for static images.
- Lazy-load feature routes with `loadComponent` / `loadChildren`.
- Use `input()`, `input.required()`, `output()`, `model()` for component APIs.

### 9. Routing
- `withViewTransitions()` is stable since v22.3: `provideRouter(routes, withViewTransitions())`.
- `withComponentInputBinding()` is stable and can bind route params/data to component inputs (including signal inputs).
- `withExperimentalPlatformNavigation()` and `withExperimentalAutoCleanupInjectors()` remain experimental — do not add them unless explicitly experimenting.
- Router error boundaries (`errorComponent` + `withErrorBoundaries()`) are **developer preview** since v22.3, not stable.

### 10. Angular Aria (stable in v22)
`npm install @angular/aria` provides 12 headless, accessible directives implementing WAI-ARIA patterns (keyboard interaction, ARIA attributes, focus management, screen-reader support). You provide markup, styles and business logic; signal forms integrate with it and test harnesses are available.

### 11. CLI, testing and tooling
- Scaffold with Angular CLI 22; `ng new` generates standalone + zoneless apps, and `--ssr` adds SSR (`server.ts`, server build target). TypeScript 6.0+ is required in v22.
- Prefer the `@angular/build` application builder; Webpack-based builders are deprecated in v22.
- Use Vitest for unit tests: `@angular/build:unit-test` runs Vitest in jsdom by default (`ng test`), with optional real browser mode via `--browsers`. Do not add Karma/Jasmine to new projects.
- Add PWA support with `ng add @angular/pwa --project <name>`.
- When in doubt, consult `context7` against `angular.dev` and the Angular CLI version in use instead of relying on older snippets.
