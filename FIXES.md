# Fixes

## 1. The page has no style at all

- Cause: the path misses a `s` at style in path `style/main.css`.
- Fix: set the CSS file path to `styles/main.css`.

## 2. The hero button has lost its label

- Cause: the `.hero a` rule overrides the `.cta` rule for the color property.
- Fix: remove the `hero a` rule declaration.

## 3. The content runs from edge to edge

- Cause: the main `.container` has no `max-width set.
- Fix: set the `max-width`to 1100px to the `.container`element.

## 4. The cards and the fields stick out on the right

- Cause: the box sizing model is set to the default `content-box`.

```css
*,
*::before,
*::after {
  margin: 0;
  padding: 0;
}
```

- Fix: set the `box-sizing` to `border-box`.

```css
*,
*::before,
*::after {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
```

## 5. The form card has the wrong frame

- Cause: there's a typo in the proper `bordr`.

```css
.waitlist-form fieldset {
  …
  bordr: 1px solid #e3e4ef;
  …
}
```

- Fix: changed the property to the right name `border`.

```css
.waitlist-form fieldset {
  padding: 1.5rem;
  margin-bottom: 1rem;
  background-color: #ffffff;
  border: 1px solid #e3e4ef;
  border-radius: 12px;
}
```

## 6. The consent checkbox drifts away from its sentence

- Cause: All inputs are set a `width: 100%`.
- Fix: add a `width:auto` in a new rule targeting the input `.waitlist-form .consent input`.

```css
.waitlist-form .consent input {
  width: auto;
}
```

## 7. The keyboard focus is invisible

- Cause: the `*:focus` rule set the outline to `none`.
- Fix: changed the `outline` to `2px solid #7c3aed`.

```css
*:focus {
  outline: 2px solid #7c3aed;
  outline-offset: 1px;
}
```
