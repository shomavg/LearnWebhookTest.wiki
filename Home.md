Welcome to the LearnWebhookTest wiki!

Using your web browser, sign in to your GitHub account.

Create a new public repository by clicking the New button and give it a meaningful name such as LearnWebhookTest.

Select the Wiki tab.

Select Create the first page.

Add some text, and then select Save Page.
Testing WebhookTesting Webhook

if (req.body.pages[0].title){
    context.res = {
        body: "Page is " + req.body.pages[0].title + ", Action is " + req.body.pages[0].action + ", Event Type is " + req.headers['x-github-event']
    };
}
else {
    context.res = {
        status: 400,
        body: ("Invalid payload for Wiki event")
    }
}