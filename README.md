# Aksjer i skattemeldingen - Accenture ESPP

A Norwegian field guide to Accenture shares and the Norwegian tax return, by Simen Keiland Fondevik. Personal understanding, not professional tax or investment advice.

[Open the live guide](https://guide.acnskatt.app/)

## Use locally

Open [index.html](index.html) in a browser. No installation, build, or server is required. GitHub Pages serves the same files unchanged.

The guide has 21 chapters, presentation and continuous-reading views, a searchable Norwegian/English glossary, interactive shielding/FIFO/V2A examples, seven savings scenarios (including an explicitly hypothetical no-documentation baseline), and a printable version of the entire guide. Start, a dedicated disclaimer, and a brief introduction to using the guide with ACN Skatt precede “Det grunnleggende”: shares (with one grid cell per share, market value, and share classes), the tax return and key dates, and ESPP. A final 20-question multiple-choice quiz covers concepts, calculations, and practical understanding before the TL;DR and sources. The first answer counts; each answer reveals an explanation and a chapter link. The quiz provides a total score, answer review, and restart. Numbered reporting tasks, key dates, and worked examples make it readable without a presenter; longer walkthroughs are expandable. Arrow keys, Page Up/Down, Space, Home, and End navigate in presentation mode when focus is outside a control. Native dialogs support Escape and focus trapping.

In chapter 8, **Start demo** opens a simulated Finans section. Other shares are prefilled, but Accenture shares are missing. Choose **Legg til aksjer** → **Jeg vil legge til utenlandske aksjer**, then **Legg til flere opplysninger** → **Metode ved dobbeltbeskatning**. Confirm the suggestion, leave wealth blank and select **Kreditfradrag** for dividends. Confirm the share card, follow the missing-information notice and open the Irish credit claim. Review the prefilled amounts and select **OK** to see an illustrative treaty limit. Select **Se oppsummering og skatteberegning** to see the Irish shares and hypothetical tax credit highlighted in a simplified summary. No data is submitted or persisted.

In chapters 13–15, select **Presentasjon** in chapter view to try visual slides. Press **D** or select **Detaljer** to toggle the full text for the current chapter. Moving to the next slide resets details. Leaving these chapters, entering reading view, or reloading exits the preview. Printing always uses the full guide.

The checklist and preferred reading view are stored locally when browser storage is available. Quiz answers last only until the page is reloaded; quiz answers and calculation inputs are not saved or sent anywhere. There is no analytics script. Fonts are requested from Google Fonts, with local fallbacks; Lucide icons are vendored locally.

## Structure

- [index.html](index.html): semantic chapter content, forms, glossary, and source links. Keep glossary entries in Norwegian alphabetical order. Use the Norwegian Tax Administration’s English terminology where available and include common alternatives (such as “cost basis”) in the searchable text. No inline styles or event handlers.
- [assets/presentation.css](assets/presentation.css): design tokens, shared components, responsive layouts, reduced motion, and print rules.
- [assets/presentation.js](assets/presentation.js): navigation, optional storage, dialogs, quizzes, and four pure example calculations.
- [assets/vendor/lucide.min.js](assets/vendor/lucide.min.js): pinned Lucide 0.468.0, including its license notice.
- [tests/presentation.test.cjs](tests/presentation.test.cjs): calculation and presentation-structure regression tests using Node's built-in test runner.

Reserve red for warnings and important notices, not neutral explanations. The share introduction uses green for the ownership example and blue for the share-class explanation.

Keep chapter IDs stable: they are shareable deep links. Legacy numbered slide links are mapped to the corresponding new chapters. To add a chapter, update the main content, both chapter menus, and the legacy mapping if needed; the runtime derives the chapter total from the document.

## Verification

With Node.js 18 or newer:

```sh
node --test tests/presentation.test.cjs
```

For UI changes, open the HTML directly and check chapter navigation, reader mode, dialogs, examples, checklist persistence, mobile layout, and print preview. Check quiz scoring for correct, incorrect, and mixed answers, locked answers, review, restart, and navigation away and back. Printing includes every quiz question, option, and explanation, regardless of quiz progress. Disabling JavaScript leaves all chapter text and quiz explanations available, but not the interactive calculations or quiz scoring.

## ACN Skatt and the legacy spreadsheet

Use [ACN Skatt](https://acnskatt.app/) for Accenture shares. Chapter 11 introduces the app. “Tidligere kalkulator” imports purchases from the old workbook, not sales. Chapter 12 keeps the original downloads available. Chapters 13–15 cover W-8 BEN, V2A and savings examples under “Skjemaer og kildeskatt”.

Download [the v2 calculator](skjermingsfradrag-kalkulator/skjermingsfradrag-kalkulator-v2.xlsx), [a completed example](skjermingsfradrag-kalkulator/skjermingsfradrag-kalkulator-eksempel.xlsx), or [the manual v1 version](skjermingsfradrag-kalkulator/skjermingsfradrag-kalkulator-v1.xlsx).

Read the workbook's Start sheet. Keep your working copy somewhere permanent and update it each tax year: shielding depends on the history of each purchase lot. The workbook supports shares outside Accenture/ESPP too; verify its assumptions for your holdings.

## Content maintenance

The factual baseline is the original March-May 2026 material, supplemented by the author's V2A processing experience in September-October 2026, not a fresh certification of current tax rules. Rates, fees, program conditions, and processing steps are explicitly dated or labeled as illustrative. Verify them against Skatteetaten, current Accenture/UBS documentation, and the taxpayer's own records before updating the guide.

Chapter 14 restores the eCerts registration and Skatteetaten attestation steps, the physical mailing requirement for the stamped and signed V2A original, and the GlobeTax address and support contact. It states the $500 processing fee as of November 2026 and explains that eCerts is the only available V2A processing route for the Accenture shares held with UBS; processing it yourself is not an alternative to paying the fee. The author mailed the original on 21 September 2026 and received confirmation of receipt and processing on 1 October; this is a personal timeline, not a processing-time guarantee. The profitability calculator explains break-even as the average shareholding whose net tax savings cover the one-off fee.

The V2A introduction states its five-year validity. The calculator models at most that single five-year period and flags longer horizons, since renewal requires another processing fee. A closed-by-default “Vis utregningen av break-even” disclosure inside the calculator shows the formula, substituted inputs, per-share saving, and division rounded up to whole shares. It updates with the inputs, including zero-saving cases.

The V2A calculator compares 0% Irish withholding with V2A against 25% without it. The default assumes a usable Norwegian credit of 15% of gross dividends, giving a net saving of 10 percentage points regardless of shielding. Users can adjust the saving if less credit is usable. The calculator does not compute the individual credit limit and excludes Irish refunds and the potential value of carried-forward credit.

Chapter 15 flags that eligibility for Norwegian credit is awaiting clarification from Skatteetaten. The credited scenarios assume sufficient Norwegian tax attributable to the foreign income category to use the lesser of actual Irish withholding and 15% of gross dividends. With NOK 10,000 gross and NOK 2,500 withheld, the assumed credit is NOK 1,500 with no, 80%, or full shielding. The corresponding net amounts are NOK 5,216, 8,243 and 9,000. The hypothetical first row assumes 30% US withholding plus 25% Irish withholding, both on gross income, without credit or shielding; this is not verified UBS treatment. Savings are measured against that hypothetical NOK 716 baseline. The comparison excludes fees, withholding refunds, and any value of carried-forward credit.
