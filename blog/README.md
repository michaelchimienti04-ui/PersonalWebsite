# Adding a blog post

No installs needed, just bash (Git Bash on Windows). Run everything from the repo root.

1. Copy the template. The file name becomes the URL, so use lowercase words and hyphens:

   ```sh
   cp blog/_template.html blog/plymouth-market-update-january-2027.html
   ```

2. Replace every `[[PLACEHOLDER]]` in the new file. `[[SLUG]]` is the file name without `.html`.
   - The title, description and dates each appear in several places in the file. Use find and replace so they all match.
   - Write the article between `ARTICLE START` and `ARTICLE END` as plain HTML. Never put it in a script: crawlers must be able to read it.
   - Write `&amp;` for `&`, and avoid double quotes in the title and description.
   - Use only real figures, and list each source with its as-of date.

3. Rebuild the blog index and sitemap:

   ```sh
   bash build-blog.sh
   ```

   It stops with an error, and writes nothing, if a post has leftover placeholders, missing tags, a wrong canonical link or mismatched dates.

4. Preview at http://localhost:8123/blog/ :

   ```sh
   python -m http.server 8123
   ```

5. Commit the new post, `blog/index.html` and `sitemap.xml`. The post goes live once that reaches `master`.

To edit an old post, change it, update its modified date (`article:modified_time` and `dateModified`), and rerun `build-blog.sh`.

## Good to know

- `blog/index.html` and `sitemap.xml` are generated. Change the index page's design in `build-blog.sh`.
- Files starting with `_` are ignored by the script, and GitHub Pages does not publish them. Name a draft `_something.html` to keep it out.
- The nav and footer are repeated in each post, the template and `build-blog.sh`. If the phone number or email changes, update all of them.
- `build-index.sh` builds the main site only. New posts don't need it.
