# Karmies Publisher On-boarding Process

A series of simple steps are necessary to begin operating as a Karmies-affiliated publisher. These steps are laid out here and may change over time as we refine our process.

1. Sign publisher contract with Karmies
  - Work with your account manager and/or sales rep to finalize this process.
2. Create the emoji keyboard content for your app.
  - Work with your account manager to finalize the details of your app's emoji categories and app configurations.
  - Your account manager will provide you with a Publisher ID when this process is complete.
3. Integrate the Karmies SDK into your app(s). See the [Integration Instructions](https://github.com/karmies/KarmiesSDK) for more information.
  - Note, if you are creating a custom integration that does not use the built-in Karmies keyboard and trigger selector, you should reach out to your Karmies account manager beforehand to discuss the planned integration. 
    - Karmies has performed several custom integration scenarios and can advise on best practices to ensure the integration process is smooth and leads to a high quality user experience.
    - Karmies can also advise on which analytics methods need to be registered in your app for any given custom integration scenario, and suggest methods for integrating those additional method calls into your app.
  - If your app already incorporates some emoji or sticker functionality, we recommend taking steps at this time to distinguish Karmies interactive emojis from other stickers in your app to avoid confusing end users. In some cases you may be able to completely remove existing emoji functionality and use Karmies exclusively in your app.
4. Send evaluation build (or staging deployment information) for your integrated app to Karmies for review prior to release.
  - Karmies needs to ensure that Karmies-specific analytics events are being published properly for purposes of billable usage tracking.
  - If performing a custom integration, Karmies may also need to review the final implementation to ensure it meets our users' expectations of a quality user experience.