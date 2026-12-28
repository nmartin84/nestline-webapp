# Nestline web app

Open **[index.html](../index.html)** directly in desktop Chrome or Edge and select **Choose workspaces folder**. The outliner runs offline from this one HTML file. The browser asks permission to read and write the folder you select. Open **Workspace outline** to edit the entire workspace tree. Expand **Notes** to see your outlines and their nested bullets, or open **Notes** from the sidebar to work in that branch.

## Try the experimental answer finder

Open **index.html** in desktop Chrome or Edge. Keyword search works offline immediately. To add semantic search, open **More options (…) → Settings → Enable MiniLM**. The first setup downloads about 35 MB from Hugging Face and jsDelivr and verifies each file. Only model and runtime files are requested. Your notes and queries stay in the browser.

Nestline saves the files under `nestline-models/all-MiniLM-L6-v2-v1/` in your selected workspaces folder. If you start in a demo or shared copy, enabling MiniLM asks you to choose a folder. This copy of Nestline remembers the location across workspaces. Once setup finishes, you can disconnect and reopen the HTML. If the browser asks for access again, choose **Reconnect model folder** in the finder. Turning MiniLM off stops the worker and keeps the files for offline reuse. To reclaim disk space, turn it off and remove that model directory.

Choose **Try the answer finder demo** on the opening screen, then click the magnifying glass beside **Where can I park my bicycle?** The sample already links the bike-rack note as an answer. Switch between **MiniLM** and **Keyword** in the finder rail to see whether each method recovered that note in its first three results.

For your own notes, open the same HTML file and select **Choose workspaces folder**. Mark a bullet with `/question`, then open **Questions & answers** and click its magnifying glass. You can also right-click the question’s bullet and choose **Questions & answers → Find possible answers in my notes**. Select a result in the left rail to highlight its source in the outline. When the source is outside the current view, an excerpt shows its text and path. Choose **Link as answer** beside the source to save the connection, or **Open source** to navigate to it. **Esc** closes the finder.

Both methods search the same text and quote bullets across the workspace, including the immediate parent heading when appropriate. MiniLM ranks by sentence similarity and BM25 ranks by matching words. Existing answer links supply the comparison labels after ranking. The prototype targets English and short passages. For long notes it uses the first 2,000 characters, and MiniLM encodes up to 256 tokens per passage. Inference runs in a browser worker. Its in-memory embeddings are reused as you compare questions in the same session.

The same HTML and build serve both modes. Run `npm run build:web` after changing the source. Run `node test/web-browser.js --check-minilm` to test the first download and subsequent offline searches in a disposable browser profile.

### Find possible backlinks

Right-click the bullet you want other notes to point to and choose **Content & links → Find possible backlinks**. You can also type `/backlinks` while editing a text or quote bullet. MiniLM and keyword search suggest source bullets across the workspace. Click a result’s text to inspect the source. **Create backlink** wraps the first matching mention in the source text, so “on the Celestial Sphere.” becomes “on the [[Celestial Sphere]].” If there is no mention to link in place, Nestline appends the reference in a separate paragraph. **Show referring bullets** opens the target’s incoming references.

For backlinks, MiniLM puts bullets that mention the full target title in their own text first. MiniLM similarity orders those mentions and fills the remaining spots with related notes. For example, searching from **Celestial Sphere** prioritizes a sentence that explicitly mentions “the celestial sphere.”

In the demo, try this on **When does the rooftop garden open?** The garden-hours note in **Site visit** is a possible source. After you create the backlink, its reference points to the question and future searches skip that note.

### Find help for a task

Open **Tasks** and click the magnifying glass beside a task. In its original outline, type `/taskhelp` or right-click its bullet and choose **Tasks → Find help for this task**. Nestline searches your notes and completed tasks using the task title, parent heading, and direct notes under the task. Select a result in the rail to read it in context. Shift-click **Open source** to read it in the other pane.

For an open task, choose **Draft next step**, edit the proposed wording, and select **Add subtask**. The new checkbox sits under the original task and links back to the selected note. To try this in a sample workspace, choose **Try the task help demo** on the opening screen and look for the earlier HDMI fix for the workshop projector.

## Writing in the web app

Choose the **Filter outline** icon at the right edge of the outline heading to open the Rule Builder and see the match count. A small dot on the icon indicates active conditions when the builder is closed. Select **Type → Task** and add **Status → In progress** to find work underway, or combine **Type → Text** with **Content → contains → performance** to find text bullets. Content matches are case-insensitive and highlighted. All conditions must match the same bullet.

The filter applies to the current outline or zoomed branch. Matching bullets appear under their parents in the usual editor, even inside previously folded branches. Click text to edit it in place, change a task’s status, or press **Enter** to add a bullet. A new or edited bullet stays visible while you type. When you leave it, the filter applies again. Click a bullet’s dot to zoom in, or Shift-click the dot to open its branch in the other pane. Close the builder to keep filtering, or choose **Clear all** to restore the full outline and its original folds.

Type `/question` to mark a bullet as an unanswered question. On an answer bullet, type `/answer`, then choose the question it answers. The picker searches the whole workspace and shows each question’s outline path. You can also right-click a bullet and open **Questions & answers** for the same commands.

Open **Questions & answers** in the sidebar or workspace outline to see every question with its answers. Click the question or answer text to edit the original block in place, just like an inline block reference. Click its bullet to open the source, or Shift-click the bullet to open it in the other pane. The first linked answer marks a question answered. **Change linked question** and **Unlink answer** update the list, and removing the last answer returns a question to **Unanswered**.

Use the filter beside the node heading to switch between **All questions**, **Unanswered**, and **Answered**. Answers appear as child bullets under their question. Use the disclosure arrow to fold them. An empty workspace shows a hollow **No questions yet** bullet.

Type `/takeaway` or right-click a bullet and choose **Takeaways → Mark as takeaway** to mark a conclusion. Click the bulb after the text to choose supporting bullets from across the workspace. Once linked, the bulb shows or hides those bullets beneath the takeaway, connected by dashed teal guides. Use **Link supporting notes…** in the bullet menu to change the selection.

While writing a supporting bullet, type `/takeaway answer` and press **Enter**, or right-click its bullet and choose **Takeaways → Answer a takeaway…**. Search by takeaway text or outline path and select a match. You can keep writing in the original bullet and link it to more than one takeaway.

Open **Takeaways** in the sidebar or workspace outline to review all marked bullets. Edit a takeaway or a supporting note inline to update its original block. Removing the takeaway mark keeps the original notes.

While editing a block, type `/` to open **Block commands** at the caret. Keep typing to filter the list. For example, `/todo` finds the checkbox command. Use **↑** or **↓** to select a command. **Enter** runs it and removes the slash and query from the block. **Esc** dismisses the menu and keeps what you typed.

Click an item and type. **Escape** ends editing and clears the selection. **Shift+Enter** inserts a line break inside a note, task, or quote. You can also paste several paragraphs into one block. **Enter** continues the outline, **Tab** nests a branch, **Shift+Tab** brings it back out, and **Alt+Up/Down** moves it with its children. **Ctrl+Enter** cycles a task through To do → In progress → Canceled → Done → To do. On a plain item it starts at To do. **Alt+Enter** adds or removes the checkbox. Use **Cmd** for Ctrl shortcuts on a Mac. Open **Shortcuts** for the full writing controls.

To start a quote, type `>` and press **Space** in an empty bullet. The quote bar appears immediately. Press **Backspace** or **Delete** in an empty quote to remove it.

Click a dot to zoom into its branch. The breadcrumb above the editor takes you back to any parent or the full outline. When the trail is too wide, select `../` to choose a hidden parent. The chevron beside a parent folds its children. Drag a dot to the upper or lower edge of another row to place it before or after that branch. Drop on the middle to nest it as the last child. From the keyboard, **Ctrl+.** zooms in, **Ctrl+,** zooms out, and **Ctrl+Shift+Up/Down** reorders siblings.

Use your browser’s **Back** and **Forward** buttons to revisit pages in the pane you last pointed at or focused. The main editor and **Side Outline** each keep their own history of branches, tags, and diary days. **Properties** follows the main editor.

### Use the right panel

Use the toolbar’s right-panel button to open **Properties** or **Side Outline**. Use Left and Right on the tab strip to switch tabs. Both tabs share the desktop width. Drag the divider or focus it and use the arrow keys to resize. Home and End select the minimum and maximum widths.

At 1080 pixels or narrower the panel starts closed and opens over the right side of the editor. Press Escape to close an inner menu first, then press it again to dismiss the panel. You can also use the close button, toolbar toggle or dimmed backdrop. Focus returns to the opener. Following a link into the main editor closes the overlay and focuses the destination.

To move a branch between open outlines, drag its dot to the other pane. With the keyboard, focus the dot, press **Shift+F10** and choose **Organize branch → Move to other pane**. Select a destination and placement, then choose **Move branch**. Undo in the destination pane to restore the branch. **Swap outlines** exchanges the main and Side Outline locations.

Use the **+** at the bottom of **Workspace outline** to create a named workspace node. Workspace nodes and notes can share a name. Click the saved node to open it, then use **Add child** to start its outline. To add a note under **Notes**, expand **Notes** and select **New node**. In **Properties**, use **Name** to rename a workspace node or edit the first line of a text or quote bullet.

Select **Properties → Icon** on a workspace node to browse the Nestline icons and the complete Lucide 1.86.0 set. Search by name or keyword, such as “gamepad” or “camera,” then select an icon. The picker works offline. [Lucide icon catalog](https://lucide.dev/icons/)

**Properties** follows the zoomed bullet while you write in its children. Select **Edit** in Task details to change status, priority, due date, reminder or repeat interval. **Source** reveals the task in its parent outline. **Linked tasks** opens other tasks it references. Set the language of a code block in Properties.

Under **Turn into**, choose **Text**, **Heading 1**, **Heading 2**, **Heading 3**, **Quote**, **Code block**, or **Table**. Choosing a different heading replaces the previous heading marker. **Text** removes it. **To-do** adds a checkbox or opens the existing task for editing. Formatting a task keeps its status and dates.

Use **Favorite** to add or remove the original from Favorites. **Duplicate branch** inserts a copy with its children immediately below the original. Zoom out to see the copy. Undo reverses the change. These commands are available on ordinary blocks.

**On this page** jumps to a direct child without leaving the branch. Open **Item actions → Content & links → Backlinks** to find referring bullets. **Metadata** includes the parent, level, direct child count and block ID, with word count, reading time and last known edit for text. The main status bar shows save status and offers retry on failure. Close the overlay first on narrow screens. Use **Workspaces** in the sidebar to manage folders.

On **Today**, the panel summarizes open work, shows the next six deadlines and links to today’s Diary entry. In **Tasks**, choose a source outline to narrow both the list and progress summary. Choose **All outlines** to reset. Grouping and status filters affect only the list. Canceled tasks are counted separately. At the main **Scratch** root, the panel counts top-level captures and open tasks at every depth.

Paste a Markdown pipe table or an HTML table into the outline to create an editable table. Pasting a table into an existing cell fills the grid from that cell. Choose **Item actions → Content & links → Turn into table** to convert a bullet. The first line becomes the header. Tab-separated text and Markdown pipe tables keep their columns. Click a cell to edit it, use **Tab** or **Shift+Tab** to move between cells, and press **Enter** to move down or add a row at the bottom. **Shift+Enter** inserts a line break in the cell. The controls beneath the table add or remove rows and columns.

Click a bullet dot, favorite, search result, or internal link to open its item in the panel you clicked. **Shift+click** in the main panel to open the item in **Side Outline**, or **Shift+click** in the side panel to open it in the main panel. The panel you clicked keeps its place when you open an item in the other panel. You can also choose **Open in Side Outline** from a bullet’s item actions.

The main pane and Side Outline use the same editor, including keyboard shortcuts, bullet menus, task controls, Markdown, and code blocks. Edits appear in both panes. Each keeps its own zoom, scroll position, and folds. **Swap outlines** exchanges the two branches.

Use **Scratch** in the sidebar for quick captures. You can also open the Scratch branch in **Side Outline**.

Bullets show emphasis, headings, and inline code as you type. Markdown markers stay visible in the active block so you can edit them. Open **More options → Colorful mode** to give bold, italic, and struck-through text distinct theme colors. Inline code has its own accent in both light and dark themes. Use headings, **bold**, *italics*, ~~strikethrough~~, inline code, and links. Multiline bullets can also contain lists, block quotes, fenced code, dividers, and pipe tables. For inline markup, try `<kbd>Esc</kbd>`, `<mark>highlight</mark>`, or `H<sub>2</sub>O`. Click the text to edit its original markup. Tags and bullet references work inside formatted prose.

Right-click the bullet dot to open **Item actions** beside it. Choose **Tasks**, **Organize branch**, or **Content & links** to see the commands in that group. On a touchscreen, press and hold the bullet. With a keyboard, focus the bullet and press **Shift+F10** or the **Menu** key. When zoomed into a branch, you can also right-click its title. Choose **Add to favorites** to pin the node in the left pane. Open **Favorites** in the workspace tree or sidebar to see your starred nodes, including entries in Diary and Scratch. Click the bullet or anywhere in its row to zoom into the original node. Hover over a row to see its outline path. Use the same item menu to remove a favorite. Favorites follow the original bullet when you rename or move it and travel with workspace JSON backups.

Right-click a bullet or open **Item actions → Share branch…** to download an editable HTML file. It contains that bullet, its descendants, and the attachments they reference. The recipient can open it offline in desktop Chrome or Edge and start writing in the shared branch. Edits autosave in that browser. **Share branch…** again downloads an updated copy to pass along. **Workspaces → Save this workspace to a folder…** keeps a copy on disk. If browser storage is unavailable, Nestline asks for a folder when the shared file first opens.

Type `[[` in a note to find another bullet. Use the arrow keys and **Enter**, or tap a match. Parent paths distinguish repeated titles. The reference shows the bullet’s name while you edit. Click the underlined name to open the referenced bullet. When other bullets mention a block, a count appears beside it. Click the count to show or hide its editable references beneath the block. References start collapsed in both the outline and focus view. Use the usual disclosure arrow to fold a branch, click its text to edit the original in place, or click its dot to open the source.

**Scratch** is a fixed section in **Workspace outline** and the sidebar. Type `[[New idea]]` or choose **Create “New idea” in Scratch** to create and link a bullet when that title is new. You can also open Scratch and use **Add child** to jot down a note directly.

The workspace remembers which branches you collapse. Zooming into a collapsed branch reveals its children for that visit. Returning to **Workspace outline** restores the fold. Workspace JSON backups carry both fold state and the identities of linked bullets.

Task progress bars start hidden. Zoom into a bullet, open **Properties**, and check **Show progress bar**. Under **Apply to**, choose **Entire branch** (this item and all descendants), **This item only**, or **Descendants only**. A child can have its own setting. Each bar counts tasks at every depth beneath its bullet and disappears when there are none. An explicitly enabled parent keeps its bar when expanded. Elsewhere in the branch, identical totals appear once and follow the fold. Canceled tasks appear separately and are excluded from the completion fraction.

**Home** opens with **Today’s note** in a new workspace. After you write, **Continue writing** shows your branch and up to three of its bullets. Click the branch title, a bullet’s text, or its dot to zoom into that item. Select **Resume writing** to return to your saved branch and cursor. Each workspace remembers its writing location in this browser. Recent outlines and open tasks appear below the preview. Click a task’s name to zoom into it, or Shift-click to open it in Side Outline. **Today’s note** opens the same daily branch throughout the day.

On desktop, the panel icon switches between the labeled sidebar and a compact icon rail. Hover over an icon to see its name. On phones, the panel icon opens the navigation drawer.

**Diary** is a fixed system node in **Workspace outline** and the sidebar. Open it to browse days by year, month, and week. **Today’s note** opens the current local date directly. The seven-day strip switches dates, and its arrows move one week at a time. Opening a date creates its page on demand. Weeks begin on Monday and appear in the month containing Thursday. The calendar headings stay in place while the bullets inside each day support normal editing, moving, and deletion.

**Tasks** is a fixed system node beneath Diary in **Workspace outline**. Expand it there or open **Tasks** from the sidebar. Each status is a collapsible parent bullet containing matching tasks from across the workspace, including Diary entries and collapsed branches.

In the focused **Tasks** view, choose **New task** and type its title. It starts as **Todo** and is saved directly under **Notes**. If the view is filtered to Done or Canceled, it switches to All tasks so the new bullet is visible.

Click a task’s text and press **Enter** to create a child bullet and start writing in it. Press **Enter** again to continue the list, **Tab** or **Shift+Tab** to change a bullet’s depth, and **Shift+Enter** for a line break. Existing child notes are editable here too. Edits autosave to the original outline. **Escape** leaves the editor, and clicking a bullet dot opens its source.

Right-click the Tasks node, sidebar entry, or page title to filter the outline or group tasks by outline, parent, priority, or due date. Keyboard users can focus the same control and press **Shift+F10**.

Click a task’s checkbox to see its current status and choose **Todo**, **In-Progress**, **Canceled**, or **Done**. In the Tasks outline, choosing a status moves the bullet into its matching group when grouped by status. Press **Escape** to dismiss the menu.

At the bottom of Home, expand **Writing activity** to see workspace totals, your writing streak, and 53 weeks of activity. One save counts when a batch of edits changes the contents or properties of one or more blocks. Hover, tap, or focus a square to see the local date and count. Use the arrow keys to explore nearby days. Tracking begins with this version, and workspace JSON backups carry the history.

Workspace search lists each matching outline once. Within each outline, `performance email` shows blocks containing both words in any order first, followed by blocks containing either word. Expand an outline to browse its matches. To search within a branch, try `fieldwork > stream`. Click a match or use the arrow keys and press Enter to zoom into that bullet and see its children.

**More options** contains focus mode, outline actions, exports, and keyboard shortcuts. Nestline follows your device’s appearance by default. Use the sun or moon button at the top right to switch between GitHub Light and GitHub Dark. Your browser remembers your choice. Choose **More options → Use device theme** to follow your device again.

Open **More options → Settings** to choose **Serif** or **Sans serif** independently for titles and body text. Drag **Font size** to scale the app from a 14 to 24 px base size. **Reset** restores 16 px. These preferences apply immediately and your browser remembers them across workspaces.

Choose **More options → Settings → Outline layout** to change how the focused item appears. The browser remembers your choice across workspaces and applies it to the main and side outlines.

- **Title** (default) shows the item as a separate heading in the title font.
- **Parent Bullet** shows the item as a bullet in the body font with its children indented below. Its ancestors remain in the toolbar.
- **Ancestor Bullets** adds clickable hollow bullets above the parent. When there are more than three ancestors, the two nearest stay visible and **…** opens the full path.

In either bullet layout, click the parent's text to edit, its blue dot to zoom out, or its chevron to fold its children for this visit. System labels stay read-only. Switching layouts leaves your notes and font choices intact.

Choose **More options → Settings → Task detail layout** to change how due dates, priorities, reminders, and repeat intervals appear across your outlines. **Second Line** puts the details beneath the node title. **Aligned Columns** lines them up along the right edge and wraps the schedule onto a second row in narrow panes. Your browser remembers the layout across workspaces.

Expand **Tags** in **Workspace outline** or open it from the sidebar to browse every hashtag alphabetically. The number beside each tag counts the bullets that use it. Click a tag to see matching notes beneath their parent bullets. Parent bullets provide read-only context unless they also match the tag. Matches ignore capitalization. Click a result’s text to edit it in place. Changes autosave to the original bullet. **Shift+Enter** adds a line break and **Enter** finishes editing. Click the bullet dot to zoom into its branch in the outline. The hashtag in the breadcrumb takes you back to the results. You can check off tagged tasks directly in the list.

Open **Attachments** from the sidebar or expand it in **Workspace outline** to browse files and pasted images linked from your workspace. Click or tap an image in a bullet or its thumbnail in **Attachments** to fit the whole image on screen. Choose **Download image** to save the original, or press **Escape** or the close button to return. Hover over an image row or focus it with the keyboard for a quick preview. Expand a filename to see the bullets that use it, including entries in Diary and Scratch. Select a bullet to jump to it. Each bullet counts once per file, even if it links to that file several times. Files with the same name and different contents appear separately.

To reuse a file, open a bullet’s **Item actions → Content & links → Attach file…**. The picker shows existing workspace attachments with image thumbnails. Search by filename and select a result to link the same file to this bullet. Choose **Choose a file from disk…** to upload a new attachment.

Paste a multiline list with **Ctrl+V** (**Cmd+V** on Mac). Each `- `, `* `, or `+ ` item becomes a bullet. Its indentation is relative to the destination, so nested items become children. An empty bullet takes the first item. Pasting at the end of an occupied bullet inserts the list after its existing children. One undo removes the whole paste.

Press **Shift+Down** inside a bullet to select from the caret to the end of the line. At the end of a parent bullet, **Shift+Down** selects the parent and all its descendants, including folded children. Press it again to extend the selection to the next visible row. To select a range with the mouse, click the first item’s text and Shift+click the last item’s text. Copy, cut, or paste with the usual shortcuts. **Select all items** in the outline actions selects the whole outline or focused branch. **Edit item syntax** in the row menu exposes the original list marker.

For a fenced code block, type three backticks or tildes in a fresh item, optionally add a language such as `python`, and press **Enter**. To attach code to an existing item, choose **Insert code block** from its bullet menu. Type or paste directly into the block. Its layout and SQL highlighting stay in place as you edit. **Enter** keeps the current indentation, and **Tab** or **Shift+Tab** indents or unindents code. Edit the language below the code. To create a sibling item, right-click the owning bullet and choose **Continue outline** under the relevant code block, or press **Ctrl+Enter** in the code editor. The block travels with its branch and saves in the original `.outline` format.

## Workspaces and migration

Open **Workspaces** at the bottom of the sidebar to switch folders or create a workspace. To migrate a saved copy, enter a new workspace name, choose your Nestline workspace JSON or previously exported portable HTML under **Import a saved copy**, then select **Create workspace**. Migration preserves the outlines, block IDs, properties, favorites, folds and activity recorded in the copy. Embedded images become regular files. A previously exported HTML file carries the snapshot from the time it was exported.

For loose `.outline` or UTF-8 `.txt` files, create a workspace and use **Import outlines**. Choosing a folder imports nested `.outline` files, preserves their relative outline names, and copies images and other files linked by relative paths within that folder.

Open the **notification bell** to review task reminders and recently imported outlines. Select a notification to open its source. **Snooze 15 min** postpones a reminder, and **Quiet delivery** collects notifications without showing banners. If two tabs edit the same outline before their saves sync, **Both versions kept** opens the preserved copy or the affected Diary or Scratch section. Folder workspaces store notification history and quiet delivery in `nestline-notifications.json`. Editable shared branches keep them in the browser.

To use a profile folder on Windows, create `%USERPROFILE%\.nestline\workspace` in File Explorer and select it when Nestline asks. You can select another writable folder, such as `Documents\Nestline`, if your browser restricts that location. The browser controls access to the chosen folder and may ask you to grant access again on a later visit. Nestline creates a separate subdirectory for each workspace.

```text
.nestline/workspace/
  Research/
    workspace.json
    assets/
      <content hash>/
        field notes.pdf
```

The editor writes notes and metadata to a readable version 3 `workspace.json`. Each outline contains ordered blocks with stable IDs, text, nesting and properties. Images and other attachments use relative links into `assets/`. Use **Item actions → Content & links → Attach file** to attach a file, or paste an image into a bullet. The app keeps the original file bytes and filename. Separate content folders let two different files keep the same name.

Copy the whole workspace folder to back it up or move it to another computer. **More options → Download workspace JSON** produces a single importable backup with the referenced attachments included. **Save portable workspace** bundles the app, notes, and referenced attachments into a fresh HTML file. Open that file and choose a folder to restore the snapshot. **Download .outline** exports the current outline as plain text with relative attachment links. The browser remembers the chosen folder handle, interface preferences and navigation state.

## Web development

Run `npm run dev` to rebuild and serve Nestline locally, or `npm run build:web` to regenerate the standalone `index.html`. The browser interface and storage code live in `web/`. The outline parser, editing commands, planning, reminders, references, and search logic live in `src/`.

Run `npm run check` to check syntax and confirm the standalone HTML matches the source. Run `npm test` for the model and workspace tests and `npm run test:web` for the browser tests. The browser tests use temporary workspaces and browser profiles with Chrome, Chromium, or Edge. Set `CHROME_PATH` if the executable is installed in another location.
