## 2025-04-17 - Variable Font Optimization
**Learning:** Google Fonts allows reducing multiple static font weight requests into a single variable font request using range syntax (`wght@300..900`). This significantly reduces the number of HTTP requests and can improve First Contentful Paint.
**Action:** Always check if requested fonts support variable ranges and consolidate multiple static weight requests into a single range-based request.

## 2025-04-17 - Minimal Change Principle
**Learning:** For specific agent personas like "Bolt", it's crucial to stick strictly to the optimization task and document it clearly with comments. Avoid adding boilerplate or unneeded files to the PR, even if they were used for local verification.
**Action:** Use temporary files for verification but ensure they are removed before final submission, and always include explanatory comments for optimizations.
