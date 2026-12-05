# Lesson data style

- Lesson files are JavaScript modules, not JSON.
- Write object property keys without quotes whenever they are valid JavaScript identifiers, including nested lesson data (for example `section`, `topics`, `title`, `content`, `subtopics`, and `details`).
- Keep quotes around string values. Do not change lesson content merely to change key formatting.
- Apply this style consistently to every object key in a lesson file being edited.
- Number top-level topic titles sequentially when the lesson uses numbered parts.
- Do not add manual numbering to subtopic or detail titles; the application numbers those levels automatically.

## Presentation content synchronization

- When the Principles and Techniques of Negotiation course includes the Rahyar product presentation, add it as its own numbered top-level topic and make one child entry for each numbered slide.
- Copy each full speaker script verbatim from the adjacent presentation text file into the matching child content. Keep slide titles free of manual “slide 1”, “slide 2”, and similar prefixes because the app numbers child entries automatically.
- Keep the slide script identical in the PowerPoint speaker notes, adjacent text file, and MetaPersonal lesson entry. Do not place the slide short display copy in place of the spoken script.
