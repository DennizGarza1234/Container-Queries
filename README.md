# Container Queries and `:has()`

## Interactive Notification Workspace

### Overview

This project demonstrates modern CSS techniques for building fluid, self-contained components.

The application contains an Interactive Notification Workspace with two identical notification cards. One card is placed inside a narrow sidebar container while the other is placed inside a wider main content container.

Both cards use the same HTML structure and CSS classes, but their layouts change according to the available space provided by their individual containers.

The project also uses the CSS `:has()` relational selector to allow each notification card to respond to the state of its own Archive checkbox.

## Learning Objectives

This lab demonstrates:

* CSS Container Queries
* `container-type: inline-size`
* `@container`
* The CSS `:has()` relational selector
* CSS Custom Properties
* Container-relative units
* Responsive Grid layouts
* Component-level state management
* CSS-only interaction
* Context-independent components
* Accessible form controls

## Technologies

* HTML5
* CSS3
* CSS Container Queries
* CSS `:has()`
* CSS Custom Properties
* CSS Grid
* CSS `clamp()`

## Project Structure

```text
week-06/
├── index.html
├── styles.css
└── README.md
```

## Component Architecture

The application contains two notification cards.

### Sidebar Card

The first notification card is placed inside:

```html
<aside class="sidebar-region">
  <div class="notification-container">
```

Because the sidebar container is narrow, the card remains in its default vertically stacked layout.

### Main Card

The second card is placed inside:

```html
<main class="main-region">
  <div class="notification-container">
```

Because this container is wider, the card reaches the container-query threshold and changes into a horizontal layout.

## Container Context

The `.notification-container` establishes the container context:

```css
.notification-container {
  container-type: inline-size;
}
```

This means the notification card can respond to the inline size of its parent container.

The component is therefore not dependent on the browser viewport.

## Default Card Layout

The default notification card uses a vertically stacked layout:

```css
.notification-card {
  display: flex;
  flex-direction: column;
}
```

This makes the component appropriate for narrow spaces.

## Container Query

Once the notification container reaches 500 pixels, the card changes to a horizontal grid:

```css
@container (min-width: 500px) {
  .notification-card {
    display: grid;
    grid-template-columns:
      minmax(100px, 0.75fr)
      minmax(0, 2fr)
      auto;
  }
}
```

The three grid columns represent:

1. The visual/icon area
2. The notification details
3. The Archive control

The key difference between a Container Query and a traditional media query is that the component responds to the size of its parent container rather than the viewport.

## State-Aware Styling

The project uses the CSS relational selector `:has()` to detect the state of the Archive checkbox.

The selector is:

```css
.notification-card:has(.archive-toggle:checked)
```

When the checkbox is checked, the parent notification card changes its CSS variables:

```css
.notification-card:has(.archive-toggle:checked) {
  --card-background: #e2e8f0;
  --card-border: #94a3b8;
  --card-text: #64748b;
  --card-message: #94a3b8;
}
```

The card also becomes slightly transparent to visually indicate that it has been archived.

## Independent Component State

Each notification card manages its own state.

For example, if the Archive checkbox on the sidebar card is selected:

* The sidebar card becomes dimmed.
* The main card remains unchanged.
* No JavaScript is required.
* No class is manually added to the card.

The same behavior works independently for the main card.

## No JavaScript

This project intentionally does not use JavaScript.

The checkbox state is handled entirely through CSS.

The process is:

1. The user checks the Archive checkbox.
2. The checkbox enters the `:checked` state.
3. `:has()` detects the checked child.
4. The parent `.notification-card` receives the archived styles.
5. The card immediately changes its appearance.

## No Viewport-Based Media Queries

The project does not use viewport-based media queries to control the notification card.

There should be no:

```css
@media
```

rules responsible for determining the card's layout.

Instead, the component uses:

```css
@container
```

This makes the component more reusable because it can be placed inside different layouts without needing to know the size of the overall screen.

## Verification

### Context Independence Test

Compare the two notification cards.

The sidebar card should remain vertically stacked because its container is narrow.

The main card should display horizontally because its container is wide enough to satisfy the 500-pixel container query.

Both cards use the same HTML classes.

### Parent-State Change Test

Click the Archive checkbox on the sidebar card.

The sidebar card should immediately become dimmed and change its background and border colors.

The main card should remain unchanged.

Next, click the Archive checkbox on the main card.

The main card should become dimmed independently.

### Code Audit

The stylesheet should contain:

```css
.notification-container {
  container-type: inline-size;
}
```

It should also contain:

```css
@container (min-width: 500px)
```

and:

```css
.notification-card:has(.archive-toggle:checked)
```

There should be no JavaScript event listeners and no viewport-based `@media` rules used to control the card's layout.

## Expected Result

The narrow sidebar should resemble:

```text
┌──────────────────────┐
│        ⚙️            │
│                      │
├──────────────────────┤
│ System Backup        │
│ Completed            │
│                      │
│ Your weekly scheduled│
│ system backup...     │
│                      │
│ ☑ Archive            │
└──────────────────────┘
```

The wider main region should resemble:

```text
┌───────────────────────────────────────────────┐
│      │ System Backup Completed    │ ☑ Archive │
│  ⚙️  │                          │             │
│      │ Your weekly scheduled... │             │
└───────────────────────────────────────────────┘
```

## Conclusion

The Interactive Notification Workspace demonstrates how modern CSS can create components that are aware of their available space and their own internal state.

Container Queries allow the notification card to change its layout based on the size of its parent container.

The `:has()` selector allows the card to react to the state of its Archive checkbox without JavaScript.

Together, these features create a reusable, context-aware component that can function independently in different areas of a web application.
