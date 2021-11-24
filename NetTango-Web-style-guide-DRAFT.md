NetTango Web projects contain all the possible issues with style, usability, and editability that NetLogo models do, plus additional complexity from their block definitions and interoperability.  Applying these standards can help ensure a NetTango Web project is not just runnable, but well-made and easy to understand, use, edit, and extend.

This guide assumes a medium level of experience with NetLogo models and NetTango Web projects.  Basic NetTango Web concepts such as workspaces, blocks, program chains, and integrating with a NetLogo model are not discussed.  See [the NetTango Web documentation](https://github.com/NetLogo/Galapagos/wiki/NetTango-Builder) and [in-depth tutorial](https://ccl.northwestern.edu/nettangoweb/tutorial/) for basic help with NetTango Web.

Projects being added to the official NetTango Web projects library must follow these guidelines.  There are exceptions to every rule, but those exceptions must be made deliberately with good cause.

# Naming

NetTango Web projects should be named using capital letters for each word with spaces between (not dashes or underscores).

- Good project names: `Wolf Sheep Predation.ntjson`, `Air Pressure Experiments.ntjson`, and so on.
- Bad project names:  `WolfSheepPred-10.ntson`, `Ant_simulations_final.ntjson`, `flocking emergent.ntjson`, and so on.

Limit punctuation in model names to what is strictly necessary, such as hyphens and apostrophes.  Some common characters that definitely cause issues on filesystems:  `\`, `/`, `:`, `*`, `?`, `"`, `<`, `>`, and `|`.  There are probably more, so keep it simple.

# Project Information - Info Tab

Information about the project should be kept in the **Info Tab** of the NetLogo model it uses.  Following [the NetLogo model info tab style guide](https://github.com/NetLogo/models/wiki/NetLogo-Style-Guide) is a good starting point, and all of the sections it describes should be included.  In the "HOW IT WORKS" section, special emphasis should be placed on explaining how the blocks interact with the NetLogo model, particularly how the procedure blocks are used.

The **Info Tab** should not only be a copy of the NetLogo model's **Info Tab** contents - it should be specific to the NetTango Web project it's a part of.

Even if the intention is to hide the info tab when using the project, perhaps because it's expected there will be an instructor-led introduction, the Info Tab must be properly filled out for a NetTango Web project to be "complete".

# NetLogo Model - Code and Integration

Practically any NetLogo model can serve as the foundation for a NetTango Web project.  Once the model is chosen, creating the project becomes a matter of choosing which parts of it should be turned into blocks that will present interesting or illuminating programming choices to the project users.

All standards from [the NetLogo model code tab style guide](https://github.com/NetLogo/models/wiki/The-CODE-Tab) also apply to NetLogo models included in NetTango Web projects.

Even though the code from NetTango Web blocks comes in "snippets", effort should be made to ensure that when the blocks are used, the snippets come together and look as much like clean, standard NetLogo code as possible.  In some cases the generated NetLogo code will be visible to the end-users, and even if not, when others edit the project to extend it they should find the code understandable.  You can see in the preview while editing a block definition how the NetLogo code will look, and you can check the block once placed in a chain to confirm everything looks good.

Here are some guidelines on adding NetLogo code to NetTango Web blocks:

- Follow normal NetLogo rules for variable and procedure names.
- Don't write overly long single lines of code; split commands onto multiple lines as normal.  Most code inputs for NetTango Web block definitions can be expanded vertically if necessary to accomodate longer blocks.
- Don't add any extraneous spaces or indentation before or after code lines, that space will make the generated code look messy.

As described in [the NetTango Web documentation](https://github.com/NetLogo/Galapagos/wiki/NetTango-Builder) and [in-depth tutorial](https://ccl.northwestern.edu/nettangoweb/tutorial/), the way NetLogo models integrate with NetTango is through procedures.  A NetTango Web block will defined a procedure, and then the NetLogo model will use that procedure in some way in its predefined code.

If any extra code is added to the NetLogo model to enable the NetTango Web block functionality that doesn't have a use on its own, it should be thoroughly documented with code comments to make its purpose clear.

One thing that should be avoided is trying to recreate each NetLogo primitive as a block.  Some blocks make sense "stand-alone", like `forward`, but using a NetTango Web project should not require a user to drag each raw NetLogo primitive into place.

One problem that's been seen with NetTango Web projects is that users have trouble seeing "where" the program chains they make get used in the NetLogo model.  While it's early in NetTango Web's existence, two common styles have emerged to handle this problem, "agent oriented" style and "button to procedure" style.  Even if neither of those styles are used, care must be taken to ensure users of the project have a way to understand where or when their code will be executed by the NetLogo model.

## Agent Oriented Style

In this style, each type of agent gets a single procedure defined in NetTango Web, and NetLogo calls that procedure during its `go` for each of those agents.  In this way the procedure block should clearly specify the "thinking" or "acting" of the agent, and it is hopefully clear to the users that the agent takes these actions on each of its "turns".

First, add a NetTango Web procedure block with this code:

```netlogo
to turtle-actions
```

![Turtle actions procedure block setup](images/NetTango-Web-agent-cognition-procedure-1.png)

Then make sure the NetLogo code uses `turtle-actions` like this:

```netlogo
to go
  ask turtles [ turtle-actions ]
  tick
end
```

![Turtle actions procedure block setup](images/NetTango-Web-agent-cognition-procedure-2.png)

And now each turtle will take the actions defined by the NetTango Web blocks on each tick.

![Turtle actions procedure block setup](images/NetTango-Web-agent-cognition-procedure-3.png)

## Button to Procedure Style

In this style, buttons in the NetLogo interface correspond directly with procedure blocks in NetTango Web.  This way it is clear to the users that hitting the button directly runs the code from the procedure.  One possible way to set this up is by having the `setup` and `go` procedures defined by NetTango Web, but any "event" you want to happen with a buttom press is a good candidate to create this way.

First, add a NetTango Web procedure block like this:

```netlogo
to change-patches
```

![Turtle actions procedure block setup](images/NetTango-Web-button-event-procedure-1.png)

Then add a button widget in the NetLogo interface that uses the `button-action` precedure.  In this example we're making it a patch button so the code will be run for each patch.  When using this style it's best when the text displayed on the widget and the title of the block match exactly.

![Turtle actions procedure block setup](images/NetTango-Web-button-event-procedure-2.png)

Now the blocks inside the `change-patches` block will be what is run when the `change-patches` button is pressed.

# Compile Errors and Tags

A NetTango Web project should not throw any errors from normal usage of loading, placing blocks, removing blocks, or changing block attributes.  The most common sources of these kinds of errors fall into two categories:

1. Mismatched block context to the procedure context its used in.
2. Blocks that create incomplete code.

For #1, imagine you have a block called **Face Home** that runs a command like, `ask turtles [ face patch 0 0 ]`.  This command can only be run by the observer, because it asks all turtles in the model to do something.  If you then have a procedure block that has a `set color red` command inside it, and you try to add you **Face Home** block to it, NetLogo will generate a compile-time error because it thinks your procedure is meant for a turtle to run due to the `set color red` command, but the **Face Home** block is observer-only.  This error will be really confusing to your project's users.

The way to fix this is to use **tags**.  This feature of NetTango Web allows you to tag blocks with strings, like "turtle", and then to tag procedure blocks and clauses with those same tags so that you cannot add blocks to places they don't belong.  When dragging a block NetTango Web will highlight the places its allowed to be dropped.  By default tags are given for the built-in agent types of NetLogo, "turtles", "links", "patches", and "observer", as well as for any breeds defined in the NetLogo model the project uses.  Custom tags beyond these can also be added as needed for a project.

Here you can see a block that only a turtle can use being tagged with `turtles`.

![Tagging a block](images/NetTango-Web-block-tags-1.png)

And here we set the clause that will contain turtle-only blocks being restricted to that tag.

![Setting required tags on a clause](images/NetTango-Web-block-tags-2.png)

For #2, it's a little more complicated, but you could image making a block that has the code `ifelse pxcor > 0 [ set color blue ]` along with two other blocks, one that has code `[ set color red ]` and another with `[ set color green ]`.  The first block on its own is not valid NetLogo code since its missing the else section, so adding it to a program chain or clause will cause a compile exception.  If one of the second or third block were added after it would become valid, but this will be very confusing for the project's users.

The way to fix this is to not attempt this sort of "beginning" and "end" block coding.  Each NetTango Web block should be valid NetLogo code on its own, and shouldn't require another block to "complete" it.  For the above example: a single `ifelse pxcor > 0 [ set color blue ] [ set color {0} ]` block could be used with a select parameter to set the second value to `red` or `green`.

# NetLogo Model - Interface

Particular care must be taken to make sure a NetTango Web project can fit onto reasonably-sized screens.  NetTango Web block workspaces take up a lot of screen space, and program block chains can grow very tall vertically.  For this reason, it's recommended that workspaces be kept to the side of the NetLogo model, and that the NetLogo model itself be kept narrow.

To keep a NetLogo model narrow, try to keep its layout in a single vertical column.  At the top put the widgets involved in setup (if any, see the **Widgets Versus Attributes** section below).  Next below them, add the `setup` and `go` buttons.  Next below them, place the model world view.  Then add any other "action" buttons and finally the model's plots.  Try to limit the number of plots, preferrably to zero, one, or two at the most.  If two plots are used, try to get them side-by side within the single column.

# Widgets Versus Attributes

Most models have some parameters used in setup and during the run.  In a pure NetLogo model many of these are specified with widgets: sliders, choosers, and inputs.  With NetTango Web there are more options for parameters, as each block can have its own set of attributes similar to the NetLogo widgets.

To avoid confusion, most parameters for a project should be specific with the block attributes.  This keeps things centralized "in the code" where the parameters are actually used.  There are exceptions, of course.  One example would be the case where getting a parameters into the blocks would over-complicate the project, like a single parameter used in `setup` in a model that uses the agent-cognition style without any setup blocks.  Here a single widget could be okay and would be simpler than adding a `setup` procedure block that exists only to have a single parameter to change.

# Hiding NetLogo Elements

The [NetTango Web project options](https://github.com/NetLogo/Galapagos/wiki/NetTango-Builder#options---visual-changes-css) have many settings for hiding NetLogo model elements.

![NetTango Web options](images/NetTango-Web-options-1.png)

Many NetTango Web projects are meant to simplify the presentation of a model idea, and part of that is stripping away anything the project user wouldn't need to be concerned with.  Most of the elements like command center, file buttons, and **Code Tab** are all okay to hide as needed.  A couple require more thought before hiding:

- The Info Tab should not be hidden unless necessary, such as when the project will only be used in a situation where it's introduced by an instructor.
- The 'Powered by NetLogo' link should generally not be hidden as we want to make sure users know what the underlying platform they are using is based on.  Exceptions might be in an environment where you really don't want users to be able to click away to an external webpage for any reason.

# Block Styles and Naming

NetTango Web styles blocks by category - procedure blocks, control blocks that contain clauses (like `ifelse` and `ask`), and command blocks.  This default setup is fine, but it's also possible to differentiate blocks by breed, giving different colors to blocks that can only be used by certain breeds, or in any other way that would be meaningful for a project and model.

If there isn't a clearly defined reason to change the default colors, they should be left in place for consistency among projects in the library.

Be aware of differences in how people see colors when designing your block schemes.  Consider how your blocks might look to colorblind people as well as people who have trouble reading text on low-contrast backgrounds.  See [the NetLogo style guide color blindness awareness section](https://github.com/NetLogo/models/wiki/The-INTERFACE-Tab#color-blindness-awareness) for more information.

Whatever names are used for blocks and their attributes, take care to keep them short to conserve screen space.  Also naming should internally consistent - if the model uses lower case for names, it should be used everywhere.

# Blank Blocks versus Premade Programs

NetTango Web projects can include premade program chains when exported for use as an ntjson file or an html page.  At the moment this is limited to a single set of program block chains, whatever you have made when you do your export.  It's up to you to decide what's appropriate to include for your use case.  Some projects will include almost-full chains that can simply be tweaked by users, others almost nothing and the users will build the code themselves.

If you do decide to not include any premade program block chains, it's still a good idea to include any procedure blocks already placed in the workspace.  These will always be required for your model and they are a good starting point for your users.
