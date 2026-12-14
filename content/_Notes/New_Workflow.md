## Final Architecture


| Site       | Domain                         | Source Repo           | Deploy Target                         |
| ---------- | ------------------------------ | --------------------- | ------------------------------------- |
| Production | https://benotdeceived.org      | BeNotDeceived-Content | AgedLace/AgedLace.github.io (main)    |
| Test       | https://test.benotdeceived.org | Quartz-Test           | AgedLace/Quartz-Test (GitHub Actions) |

The old benotdeceived.org/Quartz-Test subdirectory is gone (was part of old Jekyll site).

## Ongoing Workflow: Test -> Production

### When a Draft In Quartz-Test is Ready

 ```bash
   # 1. In Quartz-Test: ensure frontmatter has publish: true
   # 2. Copy to production repo:
   cp ~/Projects/Quartz-Test/content/<path/to/note.md> \
      ~/Projects/BeNotDeceived-Content/content/<path/to/note.md>

   # 3. Deploy production:
   cd ~/Projects/BeNotDeceived-Content
   git add content/<path/to/note.md>
   git commit -m "Promote: <note-title>"
   git push origin main
   # → Triggers GitHub Action → deploys to benotdeceived.org
 ```

### Optional:  Promotion Script

 ```bash
   ~/scripts/promote.sh "Blog/2026/12-December/my-post.md"
 ```

 (See Migration_StepByStep.md Phase 6 for the script)

### Key Points

 - Drafts stay in _Inbox/ or with publish: false in Quartz-Test
 - Only publish: true notes get promoted to production
 - Two repos = zero SEO duplicate content risk
 - Test site = real-world preview (same theme, plugins, config)

### Quick Commands


| Task              | Command                                        |
| ----------------- | ---------------------------------------------- |
| Build test        | cd ~/Projects/Quartz-Test && qbuild            |
| Deploy test       | cd ~/Projects/Quartz-Test && qsync             |
| Build Production  | cd ~/Projects/BeNotDeceived-Content  && qbuild |
| Deploy Production | cd ~/Projects/BeNotDeceived-Content && qsync   |
| Check Production  | curl -I https://benotdeceived.org              |
| Check test        | curl -I https://test.benotdeceived.org         |

