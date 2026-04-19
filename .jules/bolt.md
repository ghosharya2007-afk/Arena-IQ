## 2026-04-19 - Variable Font Optimization
**Learning:** Using variable font ranges in Google Fonts URLs (`wght@300..900`) instead of multiple static weights significantly reduces the number of network requests (from 10 to 2 in this case) while maintaining weight flexibility.
**Action:** Always check if variable fonts are available when multiple font weights are used to improve initial load performance.
