# Design Assist (beta)

Design Assist connects your own Claude (Claude Design, Cowork or a chat) to Seven Gables.
With it, Claude can read:

- the Seven Gables brand rules (logo use, colours, fonts, compliance lines);
- the print sizes, bleed and safe areas of each product (postcards, flyers, mailers,
  business cards, social posts);
- the Seven Gables logos, and your own and your team's logos;
- your own name, licence number, contact details and headshot, set up as a contact block.

Design Assist only **reads**. It does not order, print, send or change anything.

## Connect

1. Install the plugin from the `seven-gables-ai` marketplace (see the main README). In Claude Code:
   `/plugin install design-assist@seven-gables-ai`
2. In Claude, open **Settings → Plugins**, find **Design Assist**, and click **Connect**.
3. Sign in with your **Seven Gables Google account** (`@sevengables.com`). Other accounts are refused.
4. Allow Design Assist on the consent page.

If your Claude account is on a Team or Enterprise plan, an owner of that plan may need to add
the connector for the organization first.

You can also add it without the plugin: add a custom connector with this URL:

```
https://designassist.sevengables.com/mcp
```

## Start a design

Ask Claude for what you need, for example: "Make a Just Listed postcard, 11 × 6, for
123 Main Street." Claude asks a few short questions and then starts with the brand rules,
the right size and your contact block.

## If it stops answering

In Claude, open **Settings → Plugins** and click **Reconnect** on Design Assist. Claude does not
always ask you to do this itself.

## Remove it

In Claude: **Settings → Plugins**, then remove Design Assist from its **…** menu.
