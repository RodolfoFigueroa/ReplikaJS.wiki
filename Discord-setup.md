## Creating your application

1. Access the [Discord developers' portal](https://discord.com/developers) using your Discord account.
2. Click `New Application`
3. Set a name for your bot and agree to the ToS.

## Getting your application tokens
1. In the sidebar, click `OAuth2`
2. Click the `Copy` button below your Client ID, and paste it somewhere. This will be your `CLIENT_ID`.

## Configuring your bot
1. In the sidebar, click `Bot`.
2. Click `Add Bot`.
3. Click `Reset Token`, agree to it, and copy the string that appears. This will be your `TOKEN`.
4. Toggle the switch that says `Message content intent`.
5. Save your changes.

## Generating the invite link
1. Go to the `OAuth2` tab.
2. Under `Default Authorization Link` select `In-app Authorization`.
3. Select the `scopes` and `applications.commands` checkboxes.
4. Select the following permissions:
    * General permissions
        * Change nickname
        * Read messages/view channels
    * Text permissions
        * Send messages
        * Embed links
        * Attach files
        * Add reactions
5. Save your changes.