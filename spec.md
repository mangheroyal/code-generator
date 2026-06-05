# Code Generator

## Current State
- Full-stack app with Generator and My Canvas pages
- CanvasPage has property panel (color pickers, link URL, button actions) already implemented
- Resize handlers `_onResizePointerMove` and `_onResizePointerUp` are defined but NEVER wired to DOM events
- All canvas features (color pickers, link, button actions) exist in the property panel, but desktop users may have issues with:
  1. Resize not working (broken pointer event wiring)
  2. Property panel possibly getting cut off or not scrollable on desktop
  3. Code panel on the right taking up too much space leaving no room for property panel
- CodePanel has full syntax highlighting, preview, edit modes - works the same on all sizes
- codeGenerator.ts has 17 templates including calculator, registration form, quiz, etc.

## Requested Changes (Diff)

### Add
- Nothing truly new to add - all features already exist in code

### Modify
1. **Fix broken resize on canvas**: Wire `_onResizePointerMove` and `_onResizePointerUp` to the resize handle elements (onPointerMove + onPointerUp on the resize handle divs, not just onPointerDown)
2. **Ensure property panel is fully visible on desktop**: The property panel at the bottom should be scrollable and fully accessible on both mobile and desktop - it should not get clipped
3. **Make the canvas layout work on desktop**: On desktop the right code panel (320px) + left sidebar (180px) leaves ~calc(100vw - 500px) for the canvas. This is fine, but the property panel `shrink-0` at the bottom of the flex-col must not get hidden. Add overflow-y-auto to the center column if needed.
4. **Ensure the right-side code panel on desktop is always visible with full functionality** including syntax-highlighted code, edit buttons, copy buttons, preview tab - all of which should work on desktop
5. **Canvas mobile strip and toolbar**: Ensure mobile palette strip is visible and functional on mobile (md:hidden means hidden on desktop - this is CORRECT, desktop uses the sidebar). Keep this as-is.

### Remove
- Nothing to remove

## Implementation Plan
1. Fix the resize pointer event wiring: attach `onPointerMove={_onResizePointerMove}` and `onPointerUp={_onResizePointerUp}` to each resize handle div
2. Make the canvas center column `overflow-y-hidden` but ensure the property panel is accessible - consider making the main canvas area `flex-1 overflow-auto` and the property panel `shrink-0` with a max-height and overflow-y-auto
3. Test that on desktop: element selection shows property panel with color pickers + link URL + button actions
4. Verify the code panel on the right shows colorful syntax-highlighted code on desktop
5. Ensure the overall layout doesn't overflow or hide any features on either desktop or mobile
