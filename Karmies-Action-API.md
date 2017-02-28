The Karmies Action API consists of a series of URL conventions and HTML5 Message events, allowing integrators to incorporate shareable, customizable user experiences into their apps behind Karmies emojis.

## API Technology
The Karmies Action API is implemented as a web app which may be run via a standard web browser, via a webview such as those provided in the iOS or Android operating system, or via an iFrame in a website. The Karmies Action API accepts configuration parameters via URL, and information passes between the host app and the Karmies Action API through HTML5 Message events.

## Karmies Action API Workflow
The Karmies Action API works with messaging apps to create, edit and view customized Karmies emojis from within the messaging app. 

The Karmies Action API accepts URLs as input and produces URLs as output. The URLs produced by the Karmies Action API are called "Transmission Tokens", and when used as input to the Karmies Action API allow a recipient to view a saved message.

Here is a visual diagram outlining how Alice uses her messaging app to create a customized Karmies emoji and send it to her friend Bob, who then uses his messaging app to view the message.

![Customized Karmies Emoji Workflow](https://www.websequencediagrams.com/cgi-bin/cdraw?lz=CiAgICB0aXRsZSBDdXN0b21pemVkIEthcm1pZXMgQWN0aW9uIFdvcmtmbG93CgApBUFsaWNlLT4AAgUncyBNZXNzYWdpbmcgQXBwOiAqSW5zZXJ0cyAiZG9nIiBlbW9qaSBpbnRvIG0AJAVlACAkVGFwcyBvbgA4DABxCwBlEC0-AIEhD0FQSTogSW5zdGFudGlhdGUAgUAQQVBJIHJ1bnRpbWVcbiBmb3IAXA0ATxkgLT4AgXcGOiBEaXNwbGF5AEUUdXNlciBpbnRlcmZhY2UAgi0GTm90ZSBvdmVyAHcTOiBMb29rIHVwIGNvbmZpZ3VyZWQgXG4gYQCCdwVzAIEKFQCBPRMAgQoSAIB_BWFjdGl2ZQBFCFxuAFkLAIFfGSAtPgCBExUqRmlsbHMgb3V0IGZvcm0gYW5kIHRhcHMgU3VibWl0IGJ1dHRvbgCEHwYAgQcbAIQiElB1Ymxpc2ggVHJhbnNtaXNzaW9uIFRva2VuIHZpYSBldmVudACCOQ8AhGcXQ2xvc2UgdGgAg1ccAIJYBW5kIHNhdmUAXxRcbiBhdHRhY2hlZCB0bwCDajFVcGRhdGUAhXMMLCBcbiBpbmRpY2F0aW5nIGl0IGhhcyBiZWVuIGMAhmwJAIZSCwCCEBsqIACGFwVTZW5kAIJoCACFEx1Cb2IAhxISADkFZW50aXJlAIcOCACBHQdjbHVkaW5nAII9BQCCfBIAgUQFdG8AglsFcmVjaXBpZW50AIVSEABdFVJlcGxhYwCCWxRcbndpdGggZG9nAIZ0CwCBIxMAgUYHOiAqAIZ1B3MAiEgJACsIAIFXGQCIOxUAURcAiBE8IACIPBJcbiAAgVsFAIVJEgCBSCEAiA9Vc2F2ZWQAiR8FLWdlbmVyYXRlZCBpbmZvAIoCBwCDYxYAiFobAIEeDQBFGQCDFwwAiEYVUmVhZHMAhzQFAIwgBwCIVAoiAIdQBSIgd2hlbiBkb24Aik0HAHYZAIhGGmMAiBkFAIg7FACGEhUAiCkk&s=omegapple)

## URL Configuration
The Karmies Action API supports the following URL endpoint:

    https://karmies.co/{emoji}#p={publisher}&client={client}&agent={agent}
        &format={format}&action={action}&mode={mode}&e={embedded}&payload={payload}

### URL `emoji` parameter (required)
The unique `emoji` identifier is specified as a path parameter. For example, in the URL `https://karmies.co/dragon`, the specified emoji is `dragon`. In saved messages, this value comes directly from the Transmission Token published by the Karmies Action API and should not be added or modified by the host app.

### URL `publisher` parameter (required)
The `publisher` parameter represents the original host app from which the message was created. It is technically possible for the original publisher to be different from the publisher on which the message is viewed, for example if a message is sent from a user of one app to a user to a different app. When creating a message, this value should be set using the special publisher identifier provided for your app by your Karmies account manager. In saved messages, this value comes directly from the Transmission Token published by the Karmies Action API and should not be added or modified by the host app. For evaluation purposes, you may use the publisher identifier of "default".

### URL `client` parameter (required)
The `client` parameter represents the host app being used to open (or create) the message. This value should be set using the special publisher identifier provided for your app by your Karmies account manager. For evaluation purposes, you may use the publisher identifier of "default".

### URL `agent` parameter (optional)
The `agent` parameter is used to track aggregate user behavior for purposes of evaluating product performance and campaign metrics. It corresponds to the `clientID` available from the [Karmies SDK](https://github.com/karmies/KarmiesSDK). It SHOULD be provided if available, but is not strictly necessary.

### URL `mode` parameter (optional)
The Karmies Action API operates in one of three supported `mode`s.

 - `received` [Default] - In received mode, a read-only message is displayed for the intended recipient of the message. The message may be interactive, but cannot be modified or saved.
 - `Editable` - In `editable` mode, an interactive experience allows a user to create a new message or edit an existing message for the purpose of sharing that message with another person. Note that not all actions support an `editable` mode - some actions are read-only (for example, emoji profiles). In these cases, `editable` mode may be requested by the host app, and the Karmies Action API will gracefully fall back to a non-editable mode with no error.
 - `Sent` - `Sent` mode is similar to `received` mode, with one subtle distinction: The message is displayed for the author of the message, rather than the final recipient. Some messages have special actions when viewed by the final recipient. For example, a self-destructing message will self-destruct when viewed in `received` mode, but the self-destruct sequence will not activate when viewed in `sent` mode.

### URL `embedded` parameter (optional)
This optional parameter is used to transmit user-provided information in some populated messages. This value comes directly from the Transmission Token published by the Karmies Action API and should not be added or modified by the host app.

### URL `payload` parameter (optional)
This optional parameter is used to transmit user-provided information in some populated messages. This value comes directly from the Transmission Token published by the Karmies Action API and should not be added or modified by the host app.

### URL `action` parameter (optional)
This optional parameter allows the integrator to request a certain action be activated initially. By default, this option is not enabled, and the initial action displayed to the user is simply the first available action specified in the emoji configuration. The value, if specified, must be one of the actions available within the emoji configuration. See the [Karmies Emoji API documentation] for more information about accessing the list of available emoji actions.

### URL `format` parameter (optional)
This optional parameter allows the integrator to modify the user interface layout within the Karmies Action API user interface. If the value is equal to `embedded`, no navigational elements or submit buttons will be displayed. By default this option is not enabled.

## Karmies Action API URL Handling Guidelines
Here are some additional guidelines for building and transmitting Karmies Action API URLs and Transmission Tokens:

 * The host app of the user creating a new emoji is responsible for formatting a new Karmies Action API URL following the rules outlined above. These URLs may be formatted with the following parameters:
   - `emoji` (required)
   - `publisher` (required)
   - `client` (required)
   - `agent` (required)
   - `mode` (required)
   - `action` (optional)
   - `format` (optional)
 * After receiving a Transmission Token from the Karmies Action API, the host app should send the Transmission Token in messages exactly as it is, verbatim, with no changes.
   - For example, the host app should not add any additional identifiers to the Transmission Token. The Transmission Token itself is unique and the Transmission Token string itself may be used as an identifier. 
   - The host app should keep the URL encoding of the Transmission Token and send it inline with other user content in messages. For compatibility purposes, a user may copy the Transmission Token itself and open in any modern web browser to view the saved message.
 * Any app displaying an emoji which has already been saved (whether in editable, sent or received mode) should do so by appending the following URL parameters to the Transmission Token before initializing the Karmies Action API:
   - `client`
   - `agent`
   - `mode`
   - `format` (optional)

## Events
The Karmies Action API publishes and consumes HTML5 Message events in order to facilitate host app integration via webviews or iFrames.

### Events Published by the Karmies Action API
Native mobile apps embedding the Karmies Action API via a webview must define a "bridge" method accessible in the Javascript context of the webview, allowing a native method to be triggered from the webview context. **Do not  modify the global `postMessage` method in the webview directly** - the Karmies Action API relies on the default implementation of that method. To correctly invoke the "bridge" method in reaction to message events, use the following code snippet, executed in the context of the webview:

    window.parent.addEventListener('message', function handleMessageEvent(event) {
        // Invoke a "bridge" method here, passing `event.data`.
    });

The `data` property of the message event is an object which may contain one or more properties indicating what type of event has occurred:

 * `link {string}`: The `link` property indicates a URL which was navigated to by the user, and which should be opened.
 * `event {string}`: One of the following special events has occurred:
   - `"file_input_clicked"` - A user has requested to upload a file. The host app is responsible for presenting a file upload interface and invoking an `image` event (see below). **Android 4.x only**
   - `"ready"` - The Karmies Action API runtime is completely initialized and ready to respond to user inputs and programmatic events.
 * `validated {boolean}`: All necessary preconditions for saving a user-generated message have been satisfied. Note, this event is only relevant for integrators who use the `format` URL parameter to hide the submit button built in to the Karmies Action API.
 * `invalidated {boolean}`: A precondition for saving a user-generated message is no longer met. Note, this event is only relevant for integrators who use the `format` URL parameter to hide the submit button built in to the Karmies Action API user interface.
 * `token {string}`: A user-generated message has been saved. The value of this property is a Transmission Token (URL string) representing the message. The Transmission Token includes encoded information about the emoji, the host app from which the message was produced, and the information entered by the user. When the host app receives this message, it should close the Karmies Action API runtime and take any steps necessary to save the Transmission Token in memory and represent it as an interactive emoji.

### Events Consumed by the Karmies Action API

Native mobile apps embedding the Karmies Action API runtime via a webview may communicate with the Karmies Action API by invoking events from the Javascript context of the webview. To send events to the Karmies Action API, use the following code snippet, executed in the context of the webview:

    /* `data` must be an object containing event data */
    window.postMessage(data, '*');

The following event data object properties are supported:

 * `image {string}`: If provided, this event property prompts the Karmies Action API to accept an image file uploaded by the end user. Value must be a Data URL string representing a PNG, GIF, or JPEG image. **Android 4.x only**
 * `submit {boolean}`: If set, this event property prompts the Karmies Action API to submit the form containing user-generated information. Note, this event is only relevant for integrators who use the `format` URL parameter to hide the submit button built in to the Karmies Action API user interface.

## Other interfaces supported by the Karmies Action API

 * Every valid URL for the Karmies Action API is a webpage which publishes relevant Open Graph and Twitter Card metadata for social sharing. These metadata are supported by a wide variety of social networks, including Facebook, Twitter, and several messaging apps.
 * If the Karmies Action API runtime is not closed after publishing the Transmission Token event, it will display the Transmission Token and instructions on how to copy / paste to share on Twitter, Facebook and other social networks.

## Appendix: Web Sequence Diagram Source:

The following configuration was used to create the Web Sequence Diagram above:

    title Customized Karmies Action Workflow

    Alice->Alice's Messaging App: *Inserts "dog" emoji into message
    Alice->Alice's Messaging App: *Taps on "dog" emoji

    Alice's Messaging App->Karmies Action API: Instantiate Karmies Action API runtime\n for "dog" emoji
    Alice's Messaging App -> Alice: Display Karmies Action API user interface

    Note over Karmies Action API: Look up configured \n actions for "dog" emoji
    Karmies Action API -> Alice: Display interactive actions\nconfigured for "dog" emoji
    Alice -> Karmies Action API: *Fills out form and taps Submit button

    Karmies Action API -> Alice's Messaging App: Publish Transmission Token via event
    Note over Alice's Messaging App: Close the Karmies Action API runtime \n and save Transmission Token \n attached to "dog" emoji
    Alice's Messaging App -> Alice: Update "dog" emoji, \n indicating it has been customized

    Alice -> Alice's Messaging App: * Taps Send button
    Alice's Messaging App -> Bob's Messaging App: Send entire message, \n including the Transmission Token, \n to the recipient

    Note over Bob's Messaging App: Replace Transmission Token\nwith dog emoji
    Bob's Messaging App -> Bob: *Displays message

    Bob -> Bob's Messaging App: *Taps on "dog" emoji
    Bob's Messaging App->Karmies Action API: Instantiate Karmies Action API runtime \n for "dog" emoji\n with Transmission Token
    Bob's Messaging App -> Bob: Display Karmies Action API user interface

    Note over Karmies Action API: Look up saved user-generated info\n for the Transmission Token
    Karmies Action API -> Bob: Display saved user-generated info
    Bob -> Karmies Action API: *Reads the message and taps "Close" when done

    Karmies Action API -> Bob's Messaging App: Publish close event
    Note over Bob's Messaging App: Close the Karmies Action API runtime