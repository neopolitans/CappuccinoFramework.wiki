This framework is being built up to support both primary UI Systems for Unity Engine, **Immediate-Mode GUI** and **UI Toolkit**.

**Immediate-Mode GUI** is mostly supported, though some advanced features currently aren't available yet such as automatically-focused UI Controls. There are elements that have to be done manually and will in due course be included into Cappuccino.

**UI Toolkit** is being worked on and this is rapidly evolving behind the scenes, especially due to the necessity of it with Cappuccino's Visual Scripting requiring a lot of the features of UI toolkit.

Cappuccino has a few extra notable features:
- **USS Object Model**  
  *Create Unity Style Sheets using C# and automatically export them while Unity compiles script changes.*

- **Cappuccino Attributes**  
    *An Attribute Executor that can inspect methods, method callers and trigger behaviours. Cappuccino features a handful of attributes included that demonstrate how the attribute executor works. You are also able to create your own attributes.*

- **Extended Serialized Object & Serialized Property Classes**  
    *Cappuccino offers two extension classes,* ***CObject*** *and* ***CProperty***. *Both classes add extra features and are completely modular, with the core scripts only featuring the absolute necessities developers would need of the classes.*

- **Extended Editor Window - CEditor**  
    *CEditor is a class that allows developers to have basic features and semantics already included, such as* ***CEditor.size*** *and* ***CEditor.instance***.

- **Visualisers**  
    *Additional tools using Handles and Gizmos are included in Cappuccino, such as 3D or 2D directional arrows and polygon drawing.*