[Tools](https://github.com/intermine-tools) used in Staircase come in three types: 

2. **Iframe tools**: these are standalone apps, served from somewhere else, that are served in an iframe. They interact relatively seamlessly with the rest of the app. 
1. **Native tools**: as simple as it sounds.
3. **Bower tools**: included

For a tool to be included in the application, two things need to happen: 

1. It needs to exist in [the web-tools section of project.clj](https://github.com/intermine/staircase/blob/master/project.clj#L115).
2. It needs to have the relevant config set up in the [resources folder](https://github.com/intermine/staircase/tree/master/resources). Depending on the tool type, the config varies somewhat. 

See specific tool sections below for more info.

##Iframe & Native: config
An Iframe or native tool has its config folder in `resources/tools`. The only essential file is `tool.json`. This is where we define how the tool interacts with its environment. Here's a quick lowdown on what likely files you might find (or need).

### `tool.json`
This describes how the tool interacts with staircase and its environment.
Here's the [show-list tool](https://github.com/intermine-tools/show-list-tool)'s tool.json file:

    {
      "capabilities": ["now", "provider", "next"],
      "provides": ["report", "list"],
      "handles": ["item", "items", "list", "query", "ids"],
      "type": "IFrame",
      "seamless": true,
      "heading": "Details",
      "src": "http://localhost:8088/tool.html"
    }

`capabilities`: this array specifies where the tool is allowed to act / act upon. `next` allows the tool to add content to the 'next' window in steps, for example, while `now` allows the tool to generate content for the primary central 'now' pane.

`handles`: this array discusses the types of data that the tool can deal with. Steps will automatically notify a tool about data that is of the right type. It's up to the tool what it does with this data, of course. //Todo note: let's add an example here.

`type`: This is going to be either `IFrame` or `native`.

`heading`: The header for the container around the app.

`src`: (IFrame only) the URL where the standalone app exists. Note that in order for the app to interaction successfully with staircase, this needs to be a page that has been set up to send JSChannel messages. See the IFrame section for more details. 

##Iframe
Iframe tools can interact with staircase using HTML5 Cross-document messaging. We use the [JSChannel library](http://mozilla.github.io/jschannel/docs/) to make things easier.

Iframe tools probably also exist as standalone apps, but to communicate with staircase, they'll need to expose their relevant data and messages. Compare the show-list tool's [standalone app](https://github.com/intermine-tools/show-list-tool/blob/master/index.html) and its [tool.html](https://github.com/intermine-tools/show-list-tool/blob/master/tool.html). `tool.html` is designed to communicate with staircase using jsChannel.

### IFrames interacting with the application
Using the show-list tool as an example: When the user interacts with items in a tool, the tool emits a "has" message to tell the other components in the application what is going on. Components that contain a "handles" config that matches the "has" message will be notified of the new data.

>For example, when an item is selected in the show-list tool (e.g., the gene CG42269), the tool will say it has `items` (an array: `[CG42269]`) and it has an `item` (just `CG42269`, no array) as well. Staircase handles "has" messages by passing them on to tools present on the page that 'handle' that type of message item. A tool in the next steps sidebar might 'handle' an `items` by offering to export them as a list, and it might offer to handle a single `item` by showing you a report page for CG42269.
>
>To continue the example a bit further, when the user clicks on a *second* gene, the show-list tool now says that it has these `items`: `[CG42269, CG31547]`, and it will also say that it has `item`, but with an empty value. This allows the tool previously had a link to the report page to remove that link, whilst the tool that exports lists will now export a list containing more items. 

##Native

##Bower
//Todo

