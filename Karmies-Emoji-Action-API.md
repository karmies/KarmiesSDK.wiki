The Karmies Emoji Action API consists of a series of URL conventions and HTML5 Message events, allowing integrators to incorporate user experiences into their apps behind Karmies emojis.

## API Technology
The Karmies Emoji Action API is implemented as a web app which may be run via a standard web browser, via a webview such as those provided in the iOS or Android operating system, or via an iFrame in a website. The web app implementation of the Emoji Action API is referred to as the "Karmies Emoji Action Runtime". The Karmies Emoji Action Runtime accepts configuration parameters via URL, as described below, and information may be passed between the host app and the Emoji Action Runtime via HTML5 Message events.

## Karmies Emoji Action API Workflow
The Karmies Emoji Action API works with messaging apps to create customized Karmies emojis from within the messaging app, and to view customized Karmies emojis. Here is a diagram indicating how Alice uses her messaging app to create a customized Karmies emoji and send it to her friend Bob, who then uses his messaging app to view the message.

![Customized Karmies Emoji Workflow](https://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgQ3VzdG9taXplZCBLYXJtaWVzIFdvcmtmbG93CgpBbGljZS0-AAIFJ3MgTWVzc2FnaW5nIEFwcDogKkluc2VydHMgImRvZyIgZW1vamkgaW50byBtACQFZQAgIFRhcHMgb24ANAwAbQcAXRAtPkUAWQVBY3Rpb24gUnVudGltZTogSW5zdGFudGlhdGUgAA4UXG4gZm9yAFQNAIE4FSAtPiAAgWgFOiBEaXNwbGF5ADoVCgpOb3RlIG92ZXIAWhU6IExvb2sgdXAgY29uZmlndXJlZCBcbiBhAIEyBXMAexEAgUEUAHgTaW50ZXJhY3RpdmUAQwhcbgBXCwCBThUgLT4AgQ0XKkZpbGxzIG91dCBmb3JtIGFuZCB0YXBzIFN1Ym1pdCBidXR0b24KAIEAHgCDfRJQdWJsaXNoIHNwZWNpYWwgdG9rZW4gdmlhIGV2ZW50AIIwCwCEORdDbG9zZSB0aACDNRYAgkMFbmQgc2F2ZQBVD1xuIGF0dGFjaGVkIHRvAINBLVVwZGF0ZQCFNgwsIFxuIGluZGljYXRpbmcgaXQgaGFzIGJlZW4gYwCGJAkAhhUHAIF0GyogAIVaBVNlbmQAgkoIAIRiGUJvYgCGTRIANQVlbnRpcmUAhkkIAIEVB2NsdWRpbmcAgiYFAIJhDQCBNwV0bwCCPwVyZWNpcGllbnQAhSkMAFQVUmVwbGFjAIJGD1xud2l0aCBkb2cAhxIHAIEREwCBNAc6ICoAhi4HcwCHcQkKQm9iAIFBGQCHZBUAgXETAIcsSlxuIACBSgUAhQ8NAIE2HQCHQUZzYXZlZCB1c2VyLWdlbmVyYXRlZCBpbmZvAIkSBwCDMREAh3oZAIEIDQA-GQCCbwgAh2IXUmVhZHMAhl0FAIsbBwCHcgoiAIZ5BSIgd2hlbiBkb25lAIdmGgCFGRUAh3YIYwCHQAUAh2IQAIVMFQCHUh4K&s=omegapple)

## URL Configuration
Configuration of the Karmies Emoji Action Runtime is achieved through specifying URL parameters in the URL used to open the Karmies Emoji Action Runtime.

    https://karmies.co/{emoji}#p={publisher}&client={client}&agent={agent}
        &format={format}&action={action}&mode={mode}&e={embedded}&payload={payload}

### URL `emoji` parameter (required)
The unique emoji identifier is specified as a path. For example, in the URL `https://karmies.co/dragon`, the specified emoji is `dragon`.

### URL `publisher` parameter (required)
The publisher token represents the original publisher app from which the message was created. It is technically possible for the original publisher to be different from the publisher on which the message is viewed, for example if a message is sent from a user of one app to a user to a different app. When creating a message, this value should be set using the special publisher identifier provided for your app by your Karmies account manager. When opening a received message, this value should be parsed from the message token. For evaluation purposes, you may use the publisher identifier of "default".

### URL `client` parameter (required)
The client token represents the client app being used to open the message. This value should be set using the special publisher identifier provided for your app by your Karmies account manager. For evaluation purposes, you may use the publisher identifier of "default".

### URL `agent` parameter (optional)
The agent parameter is used to track aggregate user behavior for purposes of evaluating product performance and campaign metrics. It corresponds to the `clientID` available from the Karmies SDK. It SHOULD be provided if available, but is not strictly necessary.

### URL `format` parameter (optional)
This optional parameter allows the integrator to modify the user interface layout within the Emoji Action Runtime. If the value is equal to `embedded`, no navigational elements or submit buttons will be displayed. By default this option is not enabled.

### URL `action` parameter (optional)
This optional parameter allows the integrator to request a certain action be activated initially. By default, this option is not enabled, and the initial app is simply the first app specified in the emoji configuration. The value, if specified, must be one of the actions available within the emoji configuration. See the Karmies Emoji API documentation for more information about accessing the list of available emoji actions.

### URL `mode` parameter (optional)
The Karmies Emoji Action Runtime operates in one of three modes.

 - `received` [Default] - In received mode, a read-only message is displayed for the intended recipient of the message. The message may be interactive, but cannot be modified or saved.
 - `Editable` - In `editable` mode, an interactive experience allows a user to create a new message or edit an existing message for the purpose of sharing that message with another person. Note that not all actions support an `editable` mode - some actions are read-only (for example, emoji profiles). In these cases, `editable` mode may be requested by the host app, and the Emoji Action Runtime will gracefully fall back to a non-editable mode with no error.
 - `Sent` - `Sent` mode is similar to `received` mode, with one subtle distinction: The message is displayed for the author of the message, rather than the final recipient. Some messages have special actions when viewed by the final recipient, for example, a self-destructing message; these recipient-only special actions are not triggered in `sent` mode.

### URL `embedded` parameter (optional)
This optional parameter is used to transmit user-provided information in some populated messages. This value comes directly from the Karmies Emoji Action Runtime and should only be provided if parsed from a populated message token.

### URL `payload` parameter (optional)
This optional parameter is used to transmit user-provided information in some populated messages. This value comes directly from the Karmies Emoji Action Runtime and should only be provided if parsed from a populated message token.

## Events
The Karmies Emoji Action Runtime publishes and consumes HTML5 Message events in order to facilitate host app integration via webviews or iFrames.

### Events Published by the Emoji Action Runtime
Native mobile apps embedding the Emoji Action Runtime via a webview must define a "bridge" method accessible in the Javascript context of the webview, allowing a native method to be triggered from the webview context. **Do not  modify the global `postMessage` method in the webview directly** - the Emoji Action Runtime relies on the default implementation of that method. To correctly invoke the "bridge" method in reaction to message events, use the following code snippet, executed in the context of the webview:

    window.parent.addEventListener('message', function handleMessageEvent(event) {
        // Invoke a "bridge" method here, passing `event.data`.
    });

The `data` property of the message event is an object which may contain one or more properties indicating what type of event has occurred:

 * `link {string}`: The `link` property indicates a URL which was navigated to by the user, and which should be opened.
 * `event {string}`: One of the following special events has occurred:
   - `"file_input_clicked"` - A user has requested to upload a file. The host app is responsible for presenting a file upload interface and invoking an `image` event (see below). **Android 4.x only**
   - `"ready"` - The runtime is completely initialized and ready to respond to user inputs and programmatic events.
 * `validated {boolean}`: All necessary preconditions for saving a user-generated message have been satisfied. Note, this event is only relevant for integrators who use the `format` URL parameter to hide the submit button built in to the Emoji Action Runtime.
 * `invalidated {boolean}`: A precondition for saving a user-generated message is no longer met. Note, this event is only relevant for integrators who use the `format` URL parameter to hide the submit button built in to the Emoji Action Runtime.
 * `token {string}`: A user-generated message has been saved. The value of this property is a URL representing the transmission token of the message. The transmission token includes encoded information about the emoji, as well as the host app from which the message was produced and the information entered by the user. When the host app receives this message, it should close the Emoji Action Runtime and take whatever steps necessary to save the message token and represent it as an interactive emoji.

### Events Consumed by the Emoji Action Runtime

Native mobile apps embedding the Emoji Action Runtime via a webview may communicate with the Emoji Action Runtime by invoking events from the Javascript context of the webview. To send events to the Emoji Action Runtime, use the following code snippet, executed in the context of the webview:

    /* `data` must be an object containing event data */
    window.postMessage(data, '*');

The following event data object properties are supported:

 * `image {string}`: If provided, this event property prompts the Emoji Action Runtime to accept an image file uploaded by the end user. Value must be a Data URL string representing a PNG, GIF, or JPEG image. **Android 4.x only**
 * `submit {boolean}`: If set, this event property prompts the Emoji Action Runtime to submit the form containing user-generated information. Note, this event is only relevant for integrators who use the `format` URL parameter to hide the submit button built in to the Emoji Action Runtime.

## Appendix: Web Sequence Diagram Source:

The following configuration was used to create the Web Sequence Diagram above:

    title Customized Karmies Workflow

    Alice->Alice's Messaging App: *Inserts "dog" emoji into message
    Alice->Alice's Messaging App: *Taps on "dog" emoji

    Alice's Messaging App->Emoji Action Runtime: Instantiate Emoji Action Runtime\n for "dog" emoji
    Alice's Messaging App -> Alice: Display Emoji Action Runtime

    Note over Emoji Action Runtime: Look up configured \n actions for "dog" emoji
    Emoji Action Runtime -> Alice: Display interactive actions\nconfigured for "dog" emoji
    Alice -> Emoji Action Runtime: *Fills out form and taps Submit button

    Emoji Action Runtime -> Alice's Messaging App: Publish special token via event
    Note over Alice's Messaging App: Close the Emoji Action Runtime \n and save special token \n attached to "dog" emoji
    Alice's Messaging App -> Alice: Update "dog" emoji, \n indicating it has been customized

    Alice -> Alice's Messaging App: * Taps Send button
    Alice's Messaging App -> Bob's Messaging App: Send entire message, \n including the special token, \n to the recipient

    Note over Bob's Messaging App: Replace special token\nwith dog emoji
    Bob's Messaging App -> Bob: *Displays message

    Bob -> Bob's Messaging App: *Taps on "dog" emoji
    Bob's Messaging App->Emoji Action Runtime: Instantiate Emoji Action Runtime\n for "dog" emoji\n with special token
    Bob's Messaging App -> Bob: Display Emoji Action Runtime

    Note over Emoji Action Runtime: Look up saved user-generated info\n for the special token
    Emoji Action Runtime -> Bob: Display saved user-generated info
    Bob -> Emoji Action Runtime: *Reads the message and taps "Close" when done

    Emoji Action Runtime -> Bob's Messaging App: Publish close event
    Note over Bob's Messaging App: Close the Emoji Action Runtime