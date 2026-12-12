# Seven Gables Design Assist (beta)

Seven Gables Design Assist connects your own Claude (Claude Design, Cowork or a chat) to Seven Gables.
With it, Claude can read:

- the Seven Gables brand rules (logo use, colours, fonts, compliance lines);
- the print sizes, bleed and safe areas of each product (postcards, flyers, mailers,
  business cards, social posts);
- the Seven Gables logos, and your own and your team's logos;
- your own name, licence number, contact details and headshot, set up as a contact block.

Design Assist only **reads**. It does not order, print, send or change anything.

## Connect

1. In Claude, click **Plugins** in the left sidebar and add the `seven-gables-ai` marketplace (see the main README).
2. Click **Seven Gables Design Assist** to open its page. Click **Add** in the top-right corner.
3. Claude asks you to finish the setup. Click **Add…** beside the connector, keep the default settings, and click **Add**.
   If the Seven Gables sign-in page does not open, click **Connect** beside the connector.
4. Sign in with your **Seven Gables Google account** (`@sevengables.com`). Other accounts are refused.
5. Click **Allow** on the permission page. Go back to Claude and click **Done**.

In Claude Code: `/plugin install design-assist@seven-gables-ai`, then connect it from `/mcp`.

On a Seven Gables Claude Team account the plugin is already there: open **Settings → Plugins**,
scroll down to **Not active**, and click **Finish setup** next to Seven Gables Design Assist.
Then do steps 4 and 5.

You can also add it without the plugin: add a custom connector with this URL:

```
https://designassist.sevengables.com/mcp
```

## Start a design

Ask Claude for what you need, for example: "Make a Just Listed postcard, 11 × 6, for
123 Main Street." Claude asks a few short questions and then starts with the brand rules,
the right size and your contact block.

## If it stops answering

In Claude, click **Plugins** in the left sidebar and click **Reconnect** on Seven Gables Design Assist. Claude does not
always ask you to do this itself.

## Remove it

In Claude: **Plugins** in the left sidebar, then remove Seven Gables Design Assist from its **…** menu.
