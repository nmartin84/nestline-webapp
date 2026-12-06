# Nestline

Nestline is a local-first outliner for notes, tasks, and questions. Write a project plan in nested bullets. Link a question to an answer in another outline, or keep the observations behind a decision right beneath it. The web app runs from one HTML file and saves your workspace to a folder you choose.

![An open-house plan in Nestline, with nested tasks, a garden map, and visitor questions.](promo/screenshots/overview.png)

[Outlining](#build-an-outline-and-zoom-into-a-branch) · [MiniLM](#find-answers-and-past-fixes-with-minilm) · [Backlinks](#follow-a-reference-in-both-directions) · [Q&A and Takeaways](#keep-questions-answers-and-takeaways-connected) · [Side Outline, filters, and tags](#side-outline-filters-and-tags)

## Try it in two minutes

1. **Download the app.** On GitHub, open [index.html](./index.html) and choose **Download raw file**. Open the saved file in desktop Chrome or Edge.
2. **Explore with sample notes.** Choose **Try the answer finder demo**, then click the magnifying glass beside **Where can I park my bicycle?** Keyword search works immediately. You can enable MiniLM to try the same question by meaning.
3. **Start your own outline.** Reopen the downloaded HTML file and select **Choose workspaces folder**. Open **Notes** from the sidebar and select **New node**. Press **Enter** to continue an outline and **Tab** to nest a bullet.

To follow the screenshots, download the [Field notebook](examples/field-notebook.json) for outlining, filters, and tags, or the [Open house notebook](examples/open-house.json) for questions and backlinks. Open **Workspaces** at the bottom of the sidebar, enter a new workspace name, choose the JSON file under **Import a saved copy**, and select **Create workspace**.

## Build an outline and zoom into a branch

Open **Field notes** in the Field notebook. Press **Enter** to continue writing, **Tab** to nest a bullet beneath the one above it, and **Shift+Tab** to bring it back out. A parent carries its children when you move it. Use the chevron beside a parent to fold or unfold its details.

Click the dot beside **From the trail**. Its observations now fill the editor, including the sketch reminder nested beneath the stream observation. Click **Field notes** in the breadcrumb to return to the whole outline.

![Before and after clicking the dot beside From the trail. The full Field notes outline has three top-level branches. The focused view shows just the trail observations and their nested sketch reminder.](promo/screenshots/branch-zoom.png)

## Find answers and past fixes with MiniLM

A visitor asks about parking a *bicycle*. Your site notes call it a *bike rack*. MiniLM, an optional experimental search model, can find that passage by meaning. Select a result to inspect the original wording, then choose **Link as answer** to save the connection.

![MiniLM ranks the site visit first for the bicycle-parking question. The selected note mentions bike racks at the east entrance and offers Link as answer.](promo/screenshots/minilm-answers.png)

**To try MiniLM**, open **More options (…) → Settings → Enable MiniLM** and choose a folder if prompted. The first setup downloads about 35 MB. Reopen the finder and select **MiniLM**. Searches then work offline, and your notes and queries stay in the browser.

The **task help demo** on the opening screen shows another use. Click the magnifying glass beside the workshop projector task, select the earlier HDMI fix, and choose **Draft next step**. You can edit the wording before adding a subtask that links back to the fix.

![MiniLM finds a completed projector repair. The next-step field turns its HDMI 2 instruction into a subtask for the upcoming workshop.](promo/screenshots/minilm-tasks.png)

## Follow a reference in both directions

The open-house plan has one **Garden map** bullet. Two other notes mention the map in passing. Right-click the map’s bullet and choose **Content & links → Find possible backlinks**. Select a source and choose **Create backlink** to turn its mention into a link. Repeat for the other note.

![The backlink finder lists garden-map mentions in Site visit and Volunteer handover and previews the welcome-desk note.](promo/screenshots/backlink-finder.png)

Click the **2** beside **Garden map** to read both referring bullets in context. Each still belongs to its original outline, so you can follow either one back to the site visit or the volunteer handover.

![Garden map expanded to show two incoming references, one about the welcome desk and one about giving the map to tour leaders.](promo/screenshots/backlinks.png)

## Keep questions, answers, and takeaways connected

Type `/question` in a bullet to mark it as a question. On a note that answers it, type `/answer` and pick the question. Open **Questions & answers** to review the pairs together. Editing an answer there updates the original note.

![The Answered view pairs the bicycle-parking question with the bike-rack note and the rooftop-opening question with its weekday hours.](promo/screenshots/questions.png)

When the observations lead to a decision, mark it with `/takeaway`. Click its lightbulb to choose supporting bullets. In **Takeaways**, expand the two open-house decisions to read their evidence. The garden-hours note also links back to the visitor question it answers.

![Two expanded takeaways, each with two supporting notes. The bike-rack and garden-hours notes link back to their visitor questions.](promo/screenshots/takeaways.png)

## Side Outline, filters, and tags

### Write beside a source

In **Notes**, Shift-click the dot beside **Field notes** to open it in **Side Outline**. Open **Project ideas** in the main pane, then click the dot beside **From the trail** in the side pane. You can draft the field guide on the left while reading or editing observations on the right. Each pane remembers its own place.

![Project ideas open in the main pane, with the From the trail branch open for editing in Side Outline.](promo/screenshots/side-outline.png)

### Filter an outline to its unfinished work

In **Field notes**, click **Filter outline** beside the heading. Set **Type** to **Task**, then use **Add condition** to set **Status** to **To do**. The two remaining tasks appear under **Before the next walk**, where you can check them off.

![Rule Builder filtering Field notes by Type is Task and Status is To do, showing the two matching tasks beneath their parent.](promo/screenshots/outline-filter.png)

### Follow a tag across outlines

Open **Tags** and choose **#ideas**. Nestline groups three matching bullets by their original outlines, so you can see the field guide idea alongside notes from the trail and the reading list. Click a result’s text to edit it in place, or its dot to open the source branch.

![The #ideas tag groups three editable results under the Field notes, Project ideas, and Reading list outlines.](promo/screenshots/shared-tags.png)

## Go further

- **In the browser**, you can also set reminders, attach files to bullets, and export a portable copy of a workspace. [Web app guide](docs/web-app.md)
- **For development**, run `npm run dev` to build and serve the app locally. [Build and test commands](docs/web-app.md#web-development)

Nestline is [MIT licensed](LICENSE).
