# LostLink AI
A photo search prototype for a shared campus lost-and-found desk. English and Tamil. No install, server or API key.

## Run
Download index.html and open it in a modern browser. For GitHub Pages, upload index.html and this README to the root of a new repository and publish the root of main. The published app still stores reports separately in each browser. Use the same browser profile at one desk. Refresh to check persistence on your device. Browser storage policies, especially on file URLs, can limit persistence.

## Try it
1. Select the angled blue bottle. Look for the upright bottle at the top. Try the side-view backpack and the tilted calculator.
2. Select தமிழ் to repeat the search in Tamil. Switch back with English.
3. Open the found bottle. Try "wrong", then "star". The sample answer is deliberately visible. Use Mark returned after a simulated staff check. Open the returned card to reopen the report.
4. Choose Report item. Add a fictional name, location, photo and made-up detail. Saving a lost item searches found records and vice versa. Choose See all items to see your own report and open it to delete it.
5. For a harder test, photograph two differently shaped objects of the same colour. Compare each with a new photo under different lighting.

## How matching works
Canvas scales the photo to a square and samples 64 × 64 pixels. Pixels close to the estimated background get less weight. The code builds a histogram with 24 hue bins and six neutral brightness bins. It compares the square roots of normalized counts with a dot product (Bhattacharyya coefficient), then sorts by similarity. The displayed percentage is a rounded colour similarity, never an ownership probability. No neural network or external inference service runs in the app.

## Test notes
All three alternate views ranked their intended sample first among six items in the development browser. Observed scores were 96 for the bottle, 100 for the backpack and 96 for the calculator. This tiny synthetic test does not measure real-world accuracy. The demo also exercised a new file-backed report, language switching, mismatch, match, return and reopening.

## Boundaries
No accounts, synchronized database, staff authentication or secure claims. Records including the detail are stored in readable browser storage. Anyone using the same browser can access them. Use sample items only. Never enter passwords, student IDs, faces or private information. Staff must verify proof independently before a real handover. A real deployment needs authenticated access, retention controls, secure storage and field testing.

## Credits
OpenAI ChatGPT (Codex) proposed the project, generated the code and documentation, ran scripted checks and produced a demo. OpenAI image generation supplied synthetic item photos embedded in the HTML. The demo used Qt WebEngine, Python, Pillow, NumPy and FFmpeg. No external assets or libraries are required at runtime.
