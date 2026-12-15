# Living War Atlas maintenance

- Preserve existing approved geography, artwork, animation, heraldry and territorial rules. Do not overwrite the live campaign with practice data.
- The repository is the persistent source for implementation; the official league spreadsheet and Imperial Archive govern confirmed facts. Season I practice is noncanonical.
- IMPORTANT: index.html contains very large inline base64 artwork. Never return its raw contents into chat, even with line ranges. Process files outside the model context or filter tool results to short code excerpts with image payloads removed. Never paste full HTML or binary assets into conversation.
- For future maintenance, separate embedded artwork from executable code without modifying image bytes or approved visuals, using a reversible branch and visual regression checks before merging. Keep changes small and commit them to GitHub. Maintain a brief dated handover with verified file paths and unresolved tasks.
- The public live edition and practice simulation must remain separate. Verify the actual simulation path and latest approved Sororitas assets before editing; do not assume they are present in index.html.
- Do not expand preseason scope. Resume only authorized Atlas work. Use browser-hosted previews where available rather than reattaching giant files.
