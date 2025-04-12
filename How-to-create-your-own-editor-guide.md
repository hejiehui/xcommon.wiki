# Change plugin.xml
## Dependency
In plugin.xml, add gef dependency like:
`<depends>com.xrosstools.idea.gef</depends>`

## Declare extension
Add fileEditorProvider, fileTypeFactory to register your editor.
Add psi.referenceContributor if you want to support reference.

## Declare action for creating model

Example from xBehavior plugin.xml

![image](https://github.com/user-attachments/assets/c1c30f81-24c9-41d0-875b-4543fefac42a)

# Create FileType and FileTypeFactory
## FileType
Model file needs to be associate with file type, it usually extends from XmlLikeFileType.
The model file type name, description and extension are specified here.
Because it is xml, the constructor needs to invoke

```
super(XMLLanguage.INSTANCE);
```
[XbehaviorFileType](https://github.com/hejiehui/xUnit/blob/master/com.xrosstools.xunit.idea.editor/src/com/xrosstools/xunit/idea/editor/XunitFileType.java)

## FileTypeFactory
Then we need to create a customer FileTypeFactory which just need to override createFileTypes, e.g.

```
    @Override
    public void createFileTypes(@NotNull FileTypeConsumer fileTypeConsumer) {
        fileTypeConsumer.consume(XbehaviorFileType.INSTANCE, XbehaviorFileType.EXTENSION);
    }
```
[XbehaviorFileTypeFactory](https://github.com/hejiehui/xUnit/blob/master/com.xrosstools.xunit.idea.editor/src/com/xrosstools/xunit/idea/editor/XbehaviorFileTypeFactory.java)

# Implement providers
## Editor Provider
Editor provider should be extended from AbstractDiagramEditorProvider. The following methods need to be provided:

```
    public abstract FileType getFileType();
    public abstract String getExtention();
    public abstract String getEditorTypeId();
    public abstract PanelContentProvider<T> createPanelContentProvider(@NotNull Project project, @NotNull VirtualFile virtualFile);
```

## Implement PanelContentProvider
Editor panel is where model editing mainly happens. To work with editor panel, we need to implement PanelContentProvider. We usually create a subclass of AbstractPanelContentProvider which implement PanelContentProvider.

[PanelContentProvider]{PanelContentProvider}
[AbstractPanelContentProvider]{AbstractPanelContentProvider}

Methods that must be implemented:
```
    T getContent() throws Exception;
    void saveContent() throws Exception;
    ContextMenuProvider getContextMenuProvider();
    ContextMenuProvider getOutlineContextMenuProvider();
    void buildPalette(JPanel palette);
    ActionGroup createToolbar();
    EditPartFactory createEditPartFactory();
    EditPartFactory createTreePartFactory();
```

Please note that model file may be changed outside editor because of refactoring like renaming etc. So any class that refers to model needs to be changed when mode is changed:
![image](https://github.com/user-attachments/assets/bd81aa16-ce39-4370-a55b-56b7d7311f87)


### Save and load model
getContent and saveContent is where model get loaded and saved. Usually you need to create a factory class for this purpose and invoke factory class here.

### Build context menu
getContextMenuProvider and getOutlineContextMenuProvider will return ContextMenuProvider for main editing area and outline window.
You should use a different provider for each of them. UnitContextMenuProvider provides helper methods that simplifies menu creation. Check it out.

### Build palette
buildPalette creates buttons for component in palette window.

### Build toolbar
## 

# Create editor icons
It is suggested to create a class to host all icons gonna to be used. Like this:
![image](https://github.com/user-attachments/assets/4c5c68ca-c4d1-4c4f-ae24-29034f8667e5)

# Sample projects
Xross decision, state, behavior are all created using this GEF framework




