# Deficiency Detective

A closed, account-free micronutrient interview simulation for HUN1201.

## What the app does

- Randomly assigns one of 12 vitamin or mineral deficiency cases.
- Lets students type their own interview questions.
- Matches each question to a controlled patient-response bank.
- Requires students to investigate symptoms plus diet, absorption, medication, loss, or risk factors.
- Locks diagnosis attempts until the student has explored enough evidence.
- Requires one new clue after an incorrect diagnosis.
- Generates a report containing the interview transcript and the student's written analysis.
- Stores work only in the student's browser using `localStorage`.
- Uses no login, AI service, API key, database, analytics, or external library.

## Files

- `index.html` — the complete standalone app.
- `canvas-embed-code.txt` — iframe code to paste into the Canvas HTML editor.

## Publish with GitHub Pages

1. Create a new public GitHub repository.
2. Upload `index.html` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. GitHub will provide a URL similar to:

   `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`

7. Open that URL in a private/incognito window and complete a test case.

## Embed in Canvas

1. Replace the placeholder URL in `canvas-embed-code.txt`.
2. Open the Canvas Discussion or page.
3. Select the HTML editor.
4. Paste the iframe code.
5. Save and test in Student View.

Canvas or institutional security settings can occasionally block external iframes. If that happens, add the GitHub Pages URL as a standard link beneath the iframe.

## Important behavior

The assigned case is saved by browser and device. Refreshing the page does not create a new case. The **Restart This Case** button clears the student's work but keeps the same patient.

Because this is a static app, a student who deliberately inspects the source code could locate the case data. The required transcript, evidence explanation, competing diagnosis, dietary changes, and absorption strategy make the nutrient name alone insufficient for completing the assignment well.

## Customize the app

All case data is in the `CASES` array near the beginning of the JavaScript inside `index.html`.

Each topic contains:

- `id`
- student-facing topic label
- evidence group
- question quality
- matching words or phrases
- controlled patient response

After changing the app, increase `APP_VERSION` so previously saved student data does not conflict with a new case structure.

## Source boundaries

The content is designed around:

- HUN1201 Module 6: *The Vitamins*
- HUN1201 Module 7: *Water and the Minerals*

Water deficiency and water-intoxication cases are intentionally excluded.
