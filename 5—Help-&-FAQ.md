<details>
<summary>How do I view logs in order to debug my application?</summary>
<br>
If your application is not running correctly, it is possible that the key model components have been misspecified. To view the logs on your Heroku application, use the command `heroku logs --tail` from the command line. This will open up a feed with recent logs on your application and should inform the debugging process. Alternatively, you can use free Heroku add-ons, such as [Papertrail](https://elements.heroku.com/addons/papertrail), to manage logs in your web browser.
</details>