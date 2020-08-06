# Welcome to the RichTextEditing wiki!
This wiki is designed for developers, to deliver a brief overview of the software's structure and good points to start reverse engineering.
It is not designed to deliver explicit information on every class. Each class has a very descriptive class comment containing all important information on that class.

# Packages
The project consists of the following packages:
- **RichTextEditing-Core**: This contains all classes that impact the behavior of SquidWord.
- **RichTextEditing-Tests**: Here you will find all tests.
- **RichTextEditing-Tests-Utilities**: This contains utility classes that we e.g. use as superclasses for our test cases to group common behavior.
- **BaselineOfRichTextEditing**: This is the Metacello baseline of our project.

# How the gears move
This class diagram shows the connections of the projects classes and their connection to Squeaks.
![class diagram](https://github.com/hpi-swa-teaching/RichTextEditing/blob/dev/Klassendiagramm_SoSe19.svg)

The following will briefly describe each class to give you a brief overview on the core functionalities. We tried to sort them by their relevance to give new developers some good points to start things like reverse engineering.

### `RichTextEditorModel`

The core class that you will see when working with SquidWord is the `RichTextEditorModel`. It is responsible for creating the wonderful UI that you are seeing. It also holds information on the currently selected structures as well as the current document that is written into. It interacts with the `RichTextEditor` to control e.g. that text is displayed correctly.

### `RichTextEditor`
When writing text in SquidWord using the text morph, you interact with the `RichTextEditor`. It evaluates the key strokes you make and stores a `CommandHistory` to allow undo/redo of text structures. It also tells the `RichTextEditorModel` to update things like the current selected structures on receiving input events like a keyboard shortcut.

### `RichTextDocument`
The whole content you write and the structures you create are stored in the `RichTextDocument`. It is a more or less a simple container for text and acts as an interface for text modification regarding text structures.

### `TextStructure`
The `TextStructure` inherits from the internal `TextAttribute` class and follows the **Composite** pattern. It is the main component that you use in SquidWord to structure your text. Every `TextStructure` can be applied on `Text` and modifies its structure as you defined it e.g. in the `RichTextStructureEditor`. It also uses the Null Object pattern.

### `DocumentReadStream`
This class introduces a new way of working with your `RichTextDocument`. You open it like any other stream but on a `RichTextDocument`. It then provides functionalities to iteratively scan the text and retrieve information on e.g. when structures begin/end.

### `RichTextStructureEditor`
The structure editor is another user interface designed to allow users an easy access to modifying how they can structure their texts. It now also houses the so called `RichTextStructureTemplate` as a set of different structure templates that users can use to structure their text.

### `RichTextEditorSaver`
This magic class is responsible for storing `RichTextDocuments` right in your Squeak image. When using the **Save as** or **Load** functionality provided by SquidWord, this class will get active and store/return the document you asked for.

### `RichTextExportStrategy`
As the name suggests it is a strategy pattern focused on exporting a `RichTextDocument`. It provides a simple, yet effective, interface that can be easily overwritten by subclasses to define new document exporters.

### `RichTextStructureTemplate`
Yet another container, just storing predefined sets of `TextStructures`. Nothing special.

### `TextExtendability`
A very simple class, defined to store, whether a `TextStructure` applied on text will continue to be applied to text that is written after the styled text. More specific, if you select a portion of your text, apply a structure to it and place your cursor after the marked text, and finally write new text, it will determine whether or not the applied structure will also be applied on your newly written text. All defined structures default to `yes`.

### `SquidWordHelp`
This represents SquidWords help browser. When clicking the `Help` button in SquidWord, this it what will open up.