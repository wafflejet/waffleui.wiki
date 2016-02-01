# Creating an UI Object

## Define an Object

### Syntax

The syntax for creating an new object is like this:

_local **UIObject**_ = **_UIClass_**:**New(** _parameters_ **)**

## Assign an Object to its Parent

The main use for getting the object you create is to attach it to it's parent object. The parent object (a View or Screen), has a method that allows you to attach the object as it's child. Here's an example:

    local thisScreen = ScreenPort:New()
    local thisView = View:New({Left = 0, Right = 0, Top = 0, Bottom = 0}, "lightGray") --Define a fullscreen lightGray view
    local thisLabel = Label:New({Left = 0, Right = 0, Top = 0, Bottom = 0}, "black", "transparent", "Hello, World!", "center") -- Define a centered label in the view
    
    thisScreen:Add(thisView)
    thisView:Add(thisLabel)
    
    thisScreen:Draw()

The ordering is extremely important. When a object is added to its parent, its constraints are calculated. To do this, all its ancestors must have their constraints calculated.