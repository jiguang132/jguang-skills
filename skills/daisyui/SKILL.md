---
name: daisyui
description: Integrate daisyUI 5 native HTML/CSS components with Tailwind 4 and optional calendar libraries when the user selects daisyUI. Do not substitute React primitive APIs or apply it to other design systems.
---

# Native daisyUI through JGuang

Check the resource manifest for availability and pinned version before treating
JGuang as an installation source. This guide covers the accepted native CSS scope.
Use official npm packages and only the examples requested by the user, not a
clone of the entire gallery. A copied prompt is not an installation result.

## Target compatibility

Inspect the package manager, lockfile, Tailwind version, CSS entry, existing plugin
configuration, theme selector, class prefix and framework. The verified combination
is daisyUI 5.7.47 with Tailwind CSS/CLI 4.2.1. Tailwind 3 configurations need separate
migration decisions; do not overwrite them or force dependency resolution.

Ordinary daisyUI components are styled native HTML: they do not need React,
ChakraProvider, Base UI or Radix. In an existing framework, use its Tailwind 4
integration instead of creating a second CSS pipeline. For plain HTML:

```bash
npm install -D tailwindcss@4.2.1 @tailwindcss/cli@4.2.1 daisyui@5.7.47
```

In the CSS entry, preserve existing imports/configuration while adding:

```css
@import "tailwindcss";
@plugin "daisyui" {
  themes: light --default, dark --prefersdark;
}
```

Compile the actual source directory and load the resulting stylesheet. With
`src/styles.css` as input and `public` as the served directory:

```bash
npx @tailwindcss/cli -i ./src/styles.css -o ./public/styles.css --minify
```

```html
<link rel="stylesheet" href="/styles.css">
<button type="button" class="btn btn-primary">Continue</button>
```

Do not scan only JSON containing escaped HTML for Tailwind classes. Include actual
HTML/JSX source. Upstream `$$` class prefixes are documentation placeholders:
without a configured prefix, `$$btn` becomes `btn`. With a plugin prefix, map
classes consistently; do not replace unrelated text or JavaScript string values.

## Preserve native behavior

Copy the selected example's complete HTML/CSS/JS files, adapting DOM lifecycle and
events to the target framework. JSX needs native React attribute conventions and
event handlers; raw HTML inline handlers are not a React API. Never eval source
text or inject untrusted HTML as executable page content.

Native details/summary, radios, checkboxes, dialog and Popover are different
interaction models. Keep labels, unique IDs and group names. Prefer dialog's
showModal for a modal workflow and verify Escape/focus restoration. CSS-only
drawer or dropdown styles do not automatically supply focus traps or ARIA-menu
arrow keys. `btn-disabled` styling is not native disabled behavior. Indeterminate
checkboxes require the DOM property, not a string checked value.

Countdown styles do not run a timer; toast positioning does not implement a queue;
OTP inputs do not send or verify codes. Add only the business logic requested by
the user and report unavailable services instead of inventing successful results.

## Optional calendars

Choose one calendar implementation for the requested example; these are not
interchangeable APIs. Ordinary buttons/forms should not install any of them.

- Cally: `cally@0.9.2`; import the module before using calendar custom elements.
- Vanilla Calendar: `vanilla-calendar-pro@3.4.0`; initialize `Calendar` after its
  target mounts and call `destroy()` on teardown. Prefer the pinned npm module to
  the upstream CDN sample's remote script; preserve that adaptation explicitly.
- React Day Picker: `react-day-picker@9.14.0`; preserve selection state and
  handlers. React/React DOM 19.2.8 were verified, but inspect the target's peer
  compatibility rather than automatically installing or replacing React.

## Themes and verification

Use daisyUI's data-theme and native semantic classes. Theme-controller CSS does
not persist user preferences; add persistence only when requested. Keep preview
CSS and themes isolated from JGuang's shell and other systems. Check narrow layouts,
keyboard focus, labels, dark/light contrast and reduced motion. Verify target
browser support for dialog, Popover and CSS anchor positioning when used.

Compile styles from real source, run the target's relevant build/type checks and
exercise the selected controls. Clean up timers, observers, object URLs and
calendar instances. Do not create permanent duplicate validation installations
in the user's project. Report precisely which environments and interactions were
verified; a whole-gallery build can hide a missing individual-example dependency.

## Provenance

Source is pinned to daisyUI 5.7.47, commit
`c51f50130ffefb293179e6fce8de7ad3f307e45f`. Preserve MIT and separate calendar and
build-tool notices. The CSS build uses unmodified Lightning CSS (MPL-2.0); its
terms are separate from daisyUI's MIT. Preserve original notices when applicable.
Do not redistribute commercial templates or remote demo media without permission.
Demo forms, login and payment displays are not backend services. This guide does
not authorize deployment, new accounts, microphone access or unrelated changes.
