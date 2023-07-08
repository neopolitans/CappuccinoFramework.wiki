Cappuccino is a big project for a student but it is one I'm grateful that I can take on with the support of my tutors, friends and family. Because of how big this project is, I want to spend time quickly highlighting what is already set in stone for development and what is being considered or researched.

## Constants
#### Cappuccino GitHub Wiki
This framework is full of many bell, whistles and quality-of-life features for developers. Almost everything in Cappuccino has written documentation to work with Visual Studio IntelliSense (and compatible IDEs) in XML for C# with fairly clear descriptions. All existing information needs to be incorporated into dedicated Wiki pages for the repository so that developers and programmers can easily access and understand all the included features.

Additionally, new features need their own documentation and more in-depth features need to be available.

## Short Term
#### Dynamic Library Releases
As Cappuccino is designed to help developers extend Unity Engine, Dynamic Libraries are necessary so that developers can utilise required features without requiring users to install the complete framework. Keeping in tradition with Cappuccino's goal to be fully customizable, Dynamic Library files will be available in two ways; An all-in-one Library and the following Modules:

- Core Module (Required for Other Modules) - *CEditor, CObject, CProperty and everything necessary for all other parts of the framework*

- Attributes Module - *Cappuccino.Attributes for any C# Attribute execution.*

- IMGUI Module - *Cappuccino.Core.UI for all IMGUI related methods.*

##### Later Module Releases
- UIToolkit Module - *Cappuccino.UIToolkit for all UI Toolkit related methods.*

- Graphing / GraphView Module - *Cappuccino.Graphing for custom Graphs and Visual Scripting*

- Visual Scripting Module - *Cappuccino.VisualScripting for Cappuccino's Visual Scripting.*

As Cappuccino makes heavy use of Unity's own engine features, variants of Dynamic Libraries must be created and released on each platform separately. Windows will be the first release, followed by MacOS as these are the two platforms accessible for development at the time of writing.

Modules will also be created with conditional compilation in mind. This is so that if multiple developers' plugins are installed that use the framework, all plugins can refer to the first one loaded by Unity Engine whilst maintaining portability for plugins.

## Long Term
#### Visual Scripting (Active Development)
With the rising trends of game development and more people actively adopting tools such as Unreal Engine's BLUEPRINTS and Unity Engine's BOLT, Cappuccino is committed to creating it's own tools based on these through the use of Unity's GraphView API. A proof of concept exists in this build with dynamically-resolving nodes for previewing. Next steps for this system are:

- Saving and Loading Visual Scripts for Plugins
- More nodes that work for Unity's IMGUI and UIToolkit as well as Cappuccino's UI & Graph scripts. These will allow developers to utilise the systems they are most comfortable with and interchange the two at will.
- Additional optimizations for lowering processing overhead between Editor & Graph updates.
Conversion Tools to other Engines (Long-Term)

**More Nodes and additional support is being actively added. Visual Scripting is a dream goal for Cappuccino.**

#### UI Toolkit
Unity Technologies' most recent suite of tools for various applications, UI Toolkit, is a prominent and newly introduced way to construct intuitive and user-friendly UI through the use of web-development languages alongside C# or through their visual UI Builder. Cappuccino aims to provide additional behaviours that make incorporating or rebuilding in UI-Toolkit more accessible for developers and programmers used to the Immediate Mode GUI workflow.

## In-Research
#### C++ Integration
C# is a higher level language with performance costs that are less desireable compared to C++ integration. One of the biggest pieces of feedback received so far has been to incorporate C++ for improving and optimizing Cappuccino Framework for a variety of systems. The cost of this is that any custom libraries created for the framework must be compiled in both x86 and x64 architectures separately, costing more research and development. (This can probably be only x64 though.)

Challenges currently exist with this framework. Using C++ in a way that interacts with Unity Engine without sacrificing performance due to the cross-language boundary requires further research before it can be decisively put back into the development pool.