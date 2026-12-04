# Our Story — how to add a memory

The memoir page (`our-story.html`) reads its entries from `memoir/stories.json`,
newest first. To add a story:

1. **Add the photo** (if there is one) to `assets/memoir/` — for example
   `assets/memoir/first-date.jpg`.
2. **Add an entry at the top** of `memoir/stories.json`, newest first:
   ```json
   {
     "title": "The day we ...",
     "date": "One summer",
     "photo": "assets/memoir/first-date.jpg",
     "photoAlt": "Derrick and Angela at ...",
     "story": "Write the story here.\n\nA blank line starts a new paragraph."
   }
   ```
3. **Push to main.** Workers Builds deploys it automatically in about a minute.

Notes:

- `date` is optional — leave it out or use something loose like
  "The early days" if you don't know the exact date.
- `photo` is optional too — leave it as `""` for a story with no photo.
- Keep the JSON valid: commas between entries, no trailing comma after the
  last one.
