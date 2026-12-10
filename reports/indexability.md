# Indexability Audit

- Site: `https://wire.suppliers.id`
- Date: 2026-12-10
- Near-duplicate cutoff: 0.75
- Scope: tracked `.html` files (repo is source of truth)

## Summary

| Metric | Count |
|---|---:|
| Pages | 10 |
| WORTHY | 7 |
| FIX-FIRST | 1 |
| NOT-INDEXABLE | 2 |
| Hard failures | 2 |

## Per-page

| URL | Score | Verdict | Failing checks |
|---|---:|---|---|
| `/` | 80 | NOT-INDEXABLE | canonical, sitemap, title |
| `/berita/` | 80 | WORTHY | sitemap, word_count, title, meta_description, images_alt |
| `/category/uncategorized/` | 80 | WORTHY | sitemap, word_count, title, meta_description, images_alt |
| `/faq/` | 87 | WORTHY | sitemap, title, meta_description |
| `/gallery/` | 82 | WORTHY | sitemap, word_count, title, meta_description |
| `/hello-world` | 66 | FIX-FIRST | sitemap, indegree, click_depth, word_count, title, images_alt |
| `/kontak-kami/` | 82 | WORTHY | sitemap, word_count, title, meta_description |
| `/produk/` | 87 | WORTHY | sitemap, title, meta_description |
| `/tentang-kami/` | 87 | WORTHY | sitemap, title, meta_description |
| `/wp-content/uploads/wpforms/cache/` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
