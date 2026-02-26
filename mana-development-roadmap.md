## Step1: Establishment of a Foundation (✅Achieved)
- [x] Project Launch (Implementation of the `mn` Command)
- [x] Box Initialization Logic (`mn init`)
- [x] Implementation of Safety Guard (Overwrite Prevention)
- [x] Establishing a public platform (publishing to crates.io)

## Step2: Building a Scan & Judgment Engine (❌Not achieved)
- [ ] Parsing `.manabox`: Read YAML and convert to Rust structs.
- [ ] Space Scanner: Recursively list all files in the current directory.
- [ ] Sorting Logic: A filtering function that classifies files according to the rules: `file` (ignore) / `must` (required) / `select` (optional).

## Step3: Data Storage & Comment Function (❌Not achieved)
- [ ] Hash calculation: Content identification using `SHA-256`, etc.
- [ ] Storage Manager: Compress and save files to `.mana/storage`.
- [ ] Comment: Record the current state as an "object" and update `now`.

## Step4: History Management & Switching (❌Not achieved)
- [ ] Status display: Visualization of files that have been modified.
- [ ] History Display: A list of past comments (history).
- [ ] Change: Switch to a past object or another object.

## Step5: Application & Refinement
- [ ] Combine: Merge function between objects.
- [ ] UI/UX Improvements: Display of progress bars and enhanced readability through color output.
- [ ] Copy: Integration with remote systems (such as servers).
