# Assignment change notes

## (a) What changed and why

- The summary and sign-in pages use a light, readable layout with clear headings, labelled sections, keyboard focus indicators, and links and controls that are easier to activate.
- The summary explains when data is missing or unavailable instead of making an empty section look like proof that nothing applies.
- Record names can include available dates and other details. The app also includes plain-language information about asking an organization to correct its record.
- The report feature lets a person select records or missing information, explain the problem, and create a request draft in the browser. The draft can be copied or printed; it is not sent by the app.
- The existing secure-link feature remains available for sharing the summary. Anyone with that link can view the summary.

## (b) How missing or unavailable information is shown

Each record section has one of three states:

1. **Records found:** the available records are listed. If the section returns 20 records, the page says that it shows up to 20 and there may be more in the full record.
2. **Loaded with no records:** the page says, “No records were found in this section. This does not mean nothing applies to you. If you think something is missing, tell your care team.”
3. **Could not load:** the page explains that it cannot tell what is in the record, tells the person not to assume the section is empty, and offers a “Try again” button.

Allergies use stronger wording. If none were returned, the page says, “No allergy records were found. This does not mean you have no allergies. Tell your care team about any allergies you have.” If allergy information could not be loaded, it says, “We couldn't load your allergy information. Do not assume you have no allergies.” A note above the share button warns when any section could not be loaded.

## (c) Limitations of the app

- This is practice data from a test system, not a real patient's record.
- It is a snapshot from sign-in and does not update on its own. The app reads up to 20 records for each of five types: conditions, allergies, medications, vaccines, and tests and measurements, plus basic patient details.
- It does not show visit notes, procedures, or reference ranges, and it does not explain or judge results.
- The app only displays the record. It cannot change the record or send changes to a care team.
- A generated correction request is only a draft and has not been sent. The person must send it to the care team's privacy office or health records department.
- A shared summary link can be opened by anyone who has the link. The app stores a protected copy on a public demo server for the link to work, so the link should only be shared with trusted people.
- The summary is not medical advice. The correction instructions are general information, not legal advice; rules can vary by organization.

## (d) How to test accessibility

### Keyboard-only test

1. Open the summary page and use **Tab** from the top. Confirm the “Skip to main content” link appears on focus and moves to the main content when activated.
2. Continue with **Tab** and **Shift+Tab**. Confirm every focused link, button, checkbox, select, and text box has a visible focus indicator and focus is not trapped.
3. Use **Enter** or **Space** to open and close each report section. Select an item and confirm its reason and notes fields appear; select “Something is missing” and confirm its text box appears.
4. Try to create a request with no selection, then with a missing reason or missing-information text. Confirm the error is written out and focus moves to the first field that needs attention. Fix it and create the request.
5. Use the copy and print buttons. Confirm the request is copied or selected for manual copying, and print preview contains the request card only.

### Screen reader test with NVDA or VoiceOver

1. Open the page in a supported browser with NVDA (Windows) or VoiceOver (macOS/iOS) running.
2. Navigate by headings and landmarks. Confirm the main content, section names, labels, and instructions are announced clearly.
3. Select and unselect report items. Confirm the changed selection count is announced. Trigger validation errors and check that the affected field and its error are announced together.
4. Create a request and confirm the request heading receives focus. Use the copy button and confirm its status message is announced.

### Automated scan with WAVE or axe DevTools

1. Run WAVE or axe DevTools on the summary page after sign-in so the record and report controls are present.
2. Review each reported issue in context, including any contrast, label, heading, and landmark findings. Fix confirmed issues and rerun the scan.
3. Also scan the sign-in page. An automated scan is a helpful check, but it does not replace keyboard and screen reader testing.
