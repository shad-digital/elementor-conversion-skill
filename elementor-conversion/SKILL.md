---
name: elementor-conversion
description: Rebuild a website or design (Divi, another WordPress page builder, Lovable, Figma or screenshots) as an editable WordPress Elementor site, from capturing the source through the build, checks, export and go-live.
---

# Elementor conversion

A playbook for turning any design source into a WordPress site that the site owner can edit in Elementor. It covers capturing the source, planning, the build, checks, export and the Elementor steps at go-live.

Use it when the deliverable is an Elementor site. The default is a rebuild, not a redesign: the result should match the source unless a change has been agreed.

## Inputs to collect first

Ask only for what isn't already in the repo, the conversation or attached files.

- Site name and a short slug for file and plugin names
- Design source: an existing WordPress site (Divi, WPBakery, Gutenberg, another Elementor site), a Lovable preview, a Figma file, screenshots or images, or a non-WordPress site
- Where the finished site will be hosted
- Whether an Elementor Pro licence is available yet
- Content counts, taken from the sitemap or a crawl, not from the brief
- Any deliberate design changes

If an input is missing and it blocks a phase, write `TODO:` in the plan, list it under Open questions and carry on with the phases it doesn't block.

## How to work

- Write a plan before building. Work one phase at a time, tick tasks off, and stop at every **STOP** below for the user's approval.
- Build on a local or staging WordPress first. Never touch the live site until go-live.
- Ask before adding any plugin, theme or dependency.
- Ask before any change that moves a URL, such as changing a page's parent, because it changes every internal link and schema reference too.
- When something on the existing site has a pattern (button labels, section order, card wording), copy it exactly rather than inventing a new one.
- Never invent facts about the business. Leave `TODO:` and list it.

## Build rules

**Elementor**

- Everything a visitor sees is editable in Elementor. Never paste a whole section or page into an HTML widget.
- Use the Hello Elementor theme.
- If Elementor Pro isn't available where you're building, build the Pro-only parts (Theme Builder header, footer and single/archive templates, Loop Grid, Form widget) as templates and list them in `docs/pro-tasks.md` to finish once Pro is installed.
- Containers and core widgets first. A custom widget only where core widgets can't match the design or meet accessibility, with the reason written in `docs/block-map.md`.
- Custom widgets live in a `[slug]-site` plugin: extend `\Elementor\Widget_Base`, register on `elementor/widgets/register`, implement `register_controls()`, `render()` and `content_template()`, and escape all output.
- Keep the Atomic editor (v4) off while custom widgets use the v3 widget API and Loop Grid isn't atomic. Recheck this on each new build.
- Every colour and font comes from Elementor globals, including Site Settings (headings, form fields, button text). Never type a font name or hex value into the kit.
- Build repeated layouts as templates (for example "Layout: Service page", "Global: Contact section") and build pages from them. To change every page, change the template.

**Design**

- Match `design/reference/` at 375, 768 and 1440 px. Do not restyle or "improve" anything that isn't an agreed change.

**Accessibility in Elementor**

- One H1 per page and a logical heading order. Set the HTML tag on every Heading widget; don't leave the default.
- Menus, the mobile toggle, accordions and toggles must be real buttons with `aria-expanded`. Check what Elementor's widgets output, and use a custom widget where they fall short.
- Every form field has a visible label. Alt text on content images and logos; empty alt on decorative icons.
- No autoplaying motion without a pause control.

**URLs**

- Keep existing slugs unless `docs/redirects.csv` says otherwise.

## Phases

### Phase 1: capture the source (see "Source intake" below)

- Screenshots of every page at 375, 768 and 1440 px into `design/reference/` (read-only, never edited).
- Content (headings, copy, images, links, buttons) into `content/`.
- Design tokens (colours, fonts, sizes, spacing, button styles) into `docs/design-tokens.md`.
- For WordPress sources: `docs/plugin-inventory.md` listing every plugin as keep, add or drop, with what each dropped plugin did. **STOP** for approval.

### Phase 2: maps

- `docs/page-map.md`: every URL and its new template.
- `docs/redirects.csv`: every slug that changes and where it goes.
- `docs/block-map.md`: every section mapped to core widgets in a container, or to a named custom widget with the reason.
- **STOP** for approval of the block map.

### Phase 3: globals and block library

- Set global colours and fonts from the tokens, then build every block and section template.
- Done when: every block renders on a test page at all three widths, is editable in Elementor and uses only globals.

### Phase 4: pages

- Build every page from the block library and templates. Check every button and link goes somewhere real.
- Done when: every page matches its reference at three widths, apart from agreed changes.

### Phase 5: checks

- Every page opens in the Elementor editor and every section can be edited.
- One H1 per page, and an automated accessibility check (such as axe-core) shows no serious or critical issues.
- Record results in `docs/qa.md`.

### Phase 6: export and clean-install test

- `wp elementor kit export dist/[slug]-kit.zip --include=templates,site-settings,content`, plus a zip of the site plugin.
- Import into an empty WordPress with only the approved theme and plugins, and compare every page. Script anything the kit doesn't carry (media, SEO plugin data, menus).

### Phase 7: finish with Pro and go live

- Install Elementor Pro and work through `docs/pro-tasks.md`.
- See "Go-live".

## Source intake

**Divi or another WordPress builder**

- Work from a full backup of the site, restored locally. Install the approved theme and plugins fresh; never copy plugins from the backup.
- Divi's `project` post type disappears when Divi goes. Re-register it and its taxonomies (`project_category`, `project_tag`) with the same slugs in the site plugin, or every project URL breaks. Check other theme-registered post types the same way.
- Check every sitemap URL returns 200 locally before building.
- Look for odd slugs (`/1190-2/`, `/name-2/`) and add them to `redirects.csv`.
- Don't remove the old builder until its replacement is ready. Before launch, search content for leftover builder shortcodes.

**Lovable**

- If there's no code export, capture the preview's pages, styles and assets with a Playwright script and treat the capture as read-only reference for layout, components and behaviour only.
- Map each Lovable section to a block in `block-map.md`. Rebuild in Elementor containers and core widgets; never paste the captured HTML into an HTML widget.

**Figma**

- Use the Figma MCP tools when connected: read frames and variables for tokens and layout, and export assets. If it isn't connected, ask for exported frames at the three widths and a token list.

**Screenshots or images**

- Ask for each page at mobile, tablet and desktop widths. Measure colours from the images, ask for font names, and mark anything you had to estimate as `TODO:` in `design-tokens.md`.

**Any source:** validate one page end to end first, before building the rest.

## Known Elementor bugs and gotchas

These were seen in specific versions. Recheck them on your build.

- **Nested accordion (seen in 4.4.0):** duplicating an item doesn't copy its answer, and reordering drops the moved item's answer. Add items by hand and recheck every answer after reordering.
- **Test between breakpoints.** A header button can wrap onto two lines only in a narrow range of widths. Drag the width across each breakpoint, not just the three set widths.
- **Mobile menus:** Escape didn't close Elementor's mobile toggle. Test keyboard behaviour; consider a custom header widget if it can't be fixed.
- **Responsive visibility:** check nothing is hidden at laptop widths by a device visibility toggle.
- **Revisions:** revisions don't reliably capture automated builds. Publish once unchanged before testing a revision restore.
- **Cache:** in Elementor 4.3 and later, Tools, "Clear Files & Data" replaces "Regenerate CSS & Data".
- **URLs inside Elementor data:** general search-replace tools miss some of them. Always run Elementor, Tools, Replace URL as well, then Clear Files & Data.
- **Must-use plugins:** build-time helper plugins never go to live. Must-use plugins always load, and Elementor's safe mode can't turn them off.

## Driving the Elementor editor from Claude (browser)

- Open `/wp-admin/post.php?post={ID}&action=elementor` and poll until `window.elementor` and `$e` exist and the document has children before doing anything.
- Find widgets by walking `elementor.elements.toJSON({remove:['default']})` and matching `widgetType` and settings, not by guessing IDs.
- Change settings with `$e.run('document/elements/settings', {container, settings, options:{external:true}})`. Changing the model directly doesn't update the editor or save.
- If Elementor asks to take over from another user, don't. Tell the user who has the page open.
- Check each change at 375, 768 and 1440 px on the front end afterwards.

## Go-live

1. Take a full backup of the current live site first.
2. Move the site with the export package or a migration tool. If it's a full-site copy instead of the kit export, clean `wp-content/mu-plugins/` and the plugin list first.
3. Run Elementor, Tools, Replace URL (the build URL to the live https URL), then Clear Files & Data.
4. Re-save permalinks and apply the redirects in `redirects.csv`.
5. Compare the active plugin list with `docs/plugin-inventory.md`, and search content for `TODO:` and leftover builder shortcodes.
6. If the Elementor editor spins forever on every page, even in safe mode, turn on Elementor, Settings, Advanced, **Switch Editor Loader Method**. Raise `max_input_vars` to 3000 to 5000 and `WP_MEMORY_LIMIT` to 256M.

## Done when

- Every page matches the reference at three widths apart from agreed changes, and is editable in Elementor.
- Only approved plugins are active, and no build tools or old-builder residue remain.
- `docs/qa.md` shows no serious accessibility issues.
- The live site passes the go-live list above, and the user has signed off.
