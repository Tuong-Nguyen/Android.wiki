# Purpose
Run application without connection to the board successfully.

# Suggestion
Check dependencies of `MainActivity` class, stub all depending methods with "happy" returned value. For example, method `open()` of `AccessoryControl` class was called in `MainActivity`, it's used to open `UsbAccessory`, therefore we need find "happy" value and return it.

Add javadoc to methods to document what the method done and what is "happy" value.

Dependency classes
* `AccessoryControl`
* `httpClient`
* ...

# Refactoring Items:

## Main layout (main.xml)
**Problem**: Many small screen are defined in this layout which are named as fragment ex: powerOnFragment, passwordFragment, ... This makes a large file and it is hard to focus or find the correct part.

**Suggestion**: move them into separated files.

## MainActivity.java
**Problem**: There are many methods defined for sending data to the PBC (ex: sendVin - sendFleet - sendFeature - ...).

**Suggestion**: Move them in their own class.
