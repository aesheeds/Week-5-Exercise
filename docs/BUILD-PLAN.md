Here’s a small-step plan you can test in under 10 minutes per step:

**Step 1: Add a search input UI (HTML only).**

Add a labeled search bar above the services list in services.html. Test by refreshing the page and confirming the input shows up and is focusable.

**Step 2: Add basic styling (CSS only).**
Style the search bar to match the site (width, padding, border, focus state). Test by resizing the page and ensuring it still looks good on mobile.

**Step 3: Add data hooks to services (HTML only).**
Add a data-service attribute to each .service-item combining name + description (or use the text content later in JS). Test by viewing page source and verifying attributes exist.

**Step 4: Add minimal JS filter (no styling changes).**
On input, hide .service-item elements whose text doesn’t match. Test by typing “color” and confirming only color services remain.

**Step 5: Add “no results” message.**
Insert a hidden message that appears when zero items match. Test with a nonsense term like “xyz” and confirm the message appears.

**Step 6: Hide empty categories.**
If a category has no visible .service-item, hide the whole .service-category. Test by searching “keratin” and checking only the Treatments category remains visible.

**Step 7: Clear/reset behavior.**
Add a clear button or allow Esc to clear input and restore all services. Test by clearing the field and confirming everything reappears.

**Step 8: Accessibility pass.**
Add aria-live for the results message and ensure the input has a proper label. Test by using keyboard only and verifying focus styles and message updates.
