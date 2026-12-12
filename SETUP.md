# Set up Notion Connect with the Notion Connect Helper

> The latest version of this guide is at **[qaemdev.com/guides/notion-connect-setup](https://qaemdev.com/guides/notion-connect-setup)**.

Notion Connect puts your Notion databases, pages, quick capture and what's due on the XENEON EDGE. The widget gets its data through the Notion Connect Helper, a free app for Windows, which also holds your Notion sign-in. You install the helper, import the widget, then sign in to Notion in your browser and pick the pages and databases the widget may see.

Widgets you imported before the helpers came out may still say **Qaem Hub** in their messages; they mean this helper.

## Before you start

> **What you need**
>
> - **A CORSAIR XENEON EDGE** with **iCUE 5.45 or newer**, on Windows.
> - **The Notion Connect Helper**, free. Step 1 installs it.
> - **A Notion account.**

## Step 1: Install the Notion Connect Helper

1. **If Qaem Hub is installed, uninstall it first:** Settings > Apps > Installed apps > Qaem Hub > Uninstall. Do the same for a "… Module" app from qaemdev.com. The installer refuses to run while either is installed.
2. Download the latest **Notion Connect Helper** installer (`.msi`) from [Releases](https://github.com/QaemAlManasif/notion-connect-helper/releases/latest).
3. Open the downloaded file. It installs for your Windows account only: no administrator rights and no restart.

> **Expect a SmartScreen warning**
>
> The installer isn't code-signed yet, so Windows may say **Windows protected your PC**. Choose **More info**, then **Run anyway**. Each release lists the file's SHA-256, so you can check you got the file published there.

The helper starts with Windows and runs in the background, with no window and no tray icon: open **Notion Connect Helper** from the Start menu to see whether it's running, reset the widgets you allowed, or quit it.

If you used Notion Connect before, your settings and sign-in carry over: they live in `%LOCALAPPDATA%\QaemHub\data\notion`, and the helper uses the same folder.

## Step 2: Get and import the widget

1. Get the `.icuewidget` file from the Elgato Marketplace. If you bought Notion Connect on qaemdev.com, it's under [Account → Downloads](https://qaemdev.com/account/downloads). The [product page](https://qaemdev.com/products/notion-connect) links to both.
2. Double-click the file, and iCUE imports it.
3. If nothing happens, open iCUE, go to the **Widgets** section for your EDGE, use the **+** button and choose the file.

## Step 3: Place it and pick its Widget type

Drag **Notion Connect** onto a screen area of your EDGE. It lays itself out for any size, horizontal or vertical.

Its settings appear beside the layout in iCUE. Pick a **Widget type**: **Database**, **Page**, **Quick capture**, **Due soon**, **Recent pages** or **Favourites**. Then pick a **Design**: **List**, **Board**, **Focus** or **Strip**. Add the widget more than once to give each copy its own job.

## Step 4: Allow the widget

The first time the widget reaches the helper, a small window from the Notion Connect Helper asks whether **Notion Connect** may use it, with a 4-digit code. The widget shows its code too.

1. Check that the two codes match.
2. Click **Allow**.

You do this once: every copy of Notion Connect shares the approval.

> **iCUE 5.51 and newer**
>
> If iCUE asks, allow the widget to reach `127.0.0.1` under **Settings → Widget Access** in iCUE. That's the address of the Notion Connect Helper on your own PC.

## Step 5: Connect Notion and pick your pages

On the EDGE, tap **Connect Notion**.

1. Notion opens in your PC's browser. Sign in if it asks.
2. Pick the pages and databases the widget may see. It sees nothing else.
3. The tab says you're connected, and you can close it.

If the browser tab didn't open, or you closed it, tap **Open on this PC**. The sign-in finishes on the same PC that runs the Notion Connect Helper.

## Step 6: Pick a database or page

Tap the gear in the widget's header to open its **Settings**, and on the **Show** tab pick the database or page this copy shows. Until you do, the widget says **Pick a database in Settings** or **Pick a page in Settings**.

## Make each copy yours

The **Show** tab in the widget's Settings also sets a database's filter and sort, the properties under each row, quick capture presets, the databases **Due soon** looks at, and the pages you pin as **Favourites**. **Behaviour** sets what a tap and a hold do. The **Notion** tab shows who you're signed in as, how many pages and databases are shared, **Choose pages** and **Disconnect**.

## What it can access

Notion asks which pages and databases to share when you connect. Notion Connect can read, update and add content in those, and nothing else in your workspace:

- **Read** the pages and database rows you shared.
- **Change** a row's checkbox, status or select, and tick a to-do on a page.
- **Add** a row to a database, or a to-do, bullet or line to the end of a page.

The sign-in stays in the Notion Connect Helper, encrypted on your PC. The widget never sees it, and only widgets you allow can use it. The sign-in itself passes through qaemdev.com once, because Notion's sign-in needs a secret that can't ship inside an app. After that, the helper talks to Notion directly from your PC.

## Good to know

- **Share more later.** Tap **Choose pages** in the **Notion** tab and tick what the widget may see. A page or database you make later isn't shared until you add it this way.
- **Tick and change.** Tap the circle to tick a task. Hold a row to change its status or select, open it, or mark it done. Changes go straight back to Notion.
- **Opening pages.** Pages open in the Notion app when it's installed, or in your browser.
- **Notion's pace.** Notion allows about three requests a second, so the helper keeps one cache for every copy and asks only for what the widgets show.
- **Disconnect** in the widget's **Notion** tab forgets the sign-in on your PC.

## Troubleshooting

### The widget says Qaem Hub isn't running

The Notion Connect Helper isn't running. Open **Notion Connect Helper** from the Start menu to start it. If it isn't installed, install it as in Step 1.

### It says Turn on Notion Connect in Qaem Hub

The widget can't find the Notion Connect Helper. Install it as in Step 1, or open it from the Start menu if it's installed but not running.

### It says Update Qaem Hub

Your Notion Connect Helper is older than the widget. Download the newest installer from [Releases](https://github.com/QaemAlManasif/notion-connect-helper/releases/latest) and run it.

### It says Not allowed

The widget was denied in the helper's window, or nobody answered in time. If nobody answered, tap **Ask again**. If you denied it, open **Notion Connect Helper** from the Start menu and reset the allowed widgets, then allow it.

### It says Nothing is shared with Notion Connect yet

You didn't tick any pages or databases when you connected. Tap **Choose pages** and tick the ones the widget should see.

### A database or page is missing from the list

Only what you shared shows. Tap **Choose pages** in the **Notion** tab and tick it.

### Due soon says none of your shared databases has a date

Due soon needs a database with a date property. Share one with **Choose pages**, or pick the databases it looks at on the **Show** tab.

### It says your pinned pages aren't shared any more

The pages you pinned as Favourites were taken out of the share. Share them again with **Choose pages**, or pin others.

### It says Sign in to Notion again

Notion no longer accepts the sign-in, for example because the connection was removed in Notion. Tap **Connect again**.

### It says Notion asked to slow down

Notion's limits were reached. The widget says when it will try again and carries on by itself.

### It says Can't reach Notion

Your PC can't reach Notion right now. Check your connection, then tap **Try again**.
