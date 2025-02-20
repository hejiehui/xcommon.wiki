# Change plugin.xml
## Depenency
In plugin.xml, add gef dependency like:
`<depends>com.xrosstools.idea.gef</depends>`

## Declare extension
Add fileEditorProvider, fileTypeFactory to register your editor.
Add psi.referenceContributor if you want to support reference.

## Declare action for creating model

Example from xBehavior plugin.xml

![image](https://github.com/user-attachments/assets/c1c30f81-24c9-41d0-875b-4543fefac42a)

# Sample projects
Xross decision, state, behavior are all created using this GEF framework