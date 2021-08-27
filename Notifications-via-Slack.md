For sending slack notifications via Notipyer, we have to create a Slack App which will act as our bot for the workspace.

1. For creating a new app, head over to https://api.slack.com/ and select `Your Apps` on the top right. You should be signed in with the email associated with the target workspace. 
2. Select `Create New App`

<img src="https://github.com/chirag-jn/notipyer/blob/wiki/wiki-images/slack-step2.jpg" width="500">

3. Select `From scratch`. We will start building the app from scratch and you can customize it according to your requirements. 

<img src="https://github.com/chirag-jn/notipyer/blob/wiki/wiki-images/slack-step3.jpg" width="500">

4. Select a name of the app and the target workspace.

<img src="https://github.com/chirag-jn/notipyer/blob/wiki/wiki-images/slack-step4.jpg" width="500">

5. On the next page, go to the permissions option.

<img src="https://github.com/chirag-jn/notipyer/blob/wiki/wiki-images/slack-step5.jpg" width="500">

6. Scroll down to the Scopes section and under Bot Token Scopes, select `Add an OAuth Scope`

<img src="https://github.com/chirag-jn/notipyer/blob/wiki/wiki-images/slack-step6.jpg" width="500">

7. In the search box, search for `chat:write` and select that. The final should look like this.

<img src="https://github.com/chirag-jn/notipyer/blob/wiki/wiki-images/slack-step7.jpg" width="500">

8. Scroll up and on the top, select the option `Install to Workspace`

<img src="https://github.com/chirag-jn/notipyer/blob/wiki/wiki-images/slack-step8.jpg" width="500">

9. On the next page, select `Allow`

<img src="https://github.com/chirag-jn/notipyer/blob/wiki/wiki-images/slack-step9.jpg" width="500">

10. A `Bot User OAuth Token` will be visible now. Copy this token and use it further with the `Notipyer` library.

<img src="https://github.com/chirag-jn/notipyer/blob/wiki/wiki-images/slack-step10.jpg" width="500">

11. Go to your Slack workspace and open the target channel's settings. Go to to the `Integrations` section and select `Add an App`

<img src="https://github.com/chirag-jn/notipyer/blob/wiki/wiki-images/slack-step11.jpg" width="500">

12. The newly created app must be visible in the list. Select `Add`

<img src="https://github.com/chirag-jn/notipyer/blob/wiki/wiki-images/slack-step12.jpg" width="500">


The configuration is complete. Use the `Bot User OAuth Token` and the channel selected in `Step 11` further with the library. Note that you can add the same bot to multiple channels!

Have fun!
Caution: If by mistake, the Bot User OAuth Token is publicly available over the internet, Slack will disable the OAuth token and you will have to go through this process again. 