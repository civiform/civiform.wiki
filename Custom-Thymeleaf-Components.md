Custom Thymeleaf Components

For full official documentation see [Tutorial: Extending Thymeleaf](https://www.thymeleaf.org/doc/tutorials/3.1/extendingthymeleaf.html).

## Core Concepts

**Dialect**: Collection of processors that extend Thymeleaf's template processing capabilities.

**Event**: A single immutable part of element. Common events are:

| Interface Name | Description | Example |
|---|---|---|
| `IOpenElementTag` | Opening tag of an element | `<div>` |
| `ICloseElementTag` | Closing tag of an element | `</div>` |
| `IStandaloneElementTag` | Self-closing/standalone element | `<br/>`, `<input/>` |
| `IText` | Text content between tags | Text nodes |
| `IComment` | HTML/XML comments | `<!-- comment -->` |
| `ICDATASection` | CDATA sections | `<![CDATA[...]]>` |
| `IDocType` | Document type declaration | `<!DOCTYPE html>` |
| `IProcessingInstruction` | XML processing instructions | `<?xml ... ?>` |
| `IXMLDeclaration` | XML declaration at document start | `<?xml version="1.0"?>` |

**Processor**: Executes logic when Thymeleaf encounters specific elements. Two main types:
- **Element Tag Processor** - Works with single tag
- **Element Model Processor** - Works with entire elements including child markup.

**Template Mode**: The format used by the template (html, xml, text, etc).

**Precedence**: Execution order. Lower numbers run first.
- Built-in Thymeleaf processors are typically: 100-1200
- Recommend default for custom processor: 1000

**Prefix**: This is the namespace name. If you have `<my:card>`, `my` is the prefix.

**Model**: Linear sequence of template events (tags, text, etc.). Not a DOM tree.

**Model Factory**: Creates new events and models. Use this when you want to add HTML elements/attributes.


## Tag Processor vs Model Processor

### Element Tag Processor

**Extend**: `org.thymeleaf.processor.element.AbstractElementTagProcessor`

**When to Use**:
- Simple tag transformations
- No need to access element body
- Standalone/self-closing elements

**Example**:

Before:

```html
<my:icon/>
```

After: 

```html
<i class="fa fa-icon"></i>
```

### Element Model Processor

**Extend**: `org.thymeleaf.processor.element.AbstractElementModelProcessor`

**When to Use**:
- Need to access/modify element children
- Wrapping content with markup
- Complex nested structures
- Analyzing child content

**Example**: 

Before:

```html
<my:card>
    <span class="bold">content</span>
</my:card>
```

After:
```html
<div class="card">
    <h1>Heading</h1>
    <div>
        <span class="bold">content</span>
    </div>
</div>
```

### Performance Note

Element Tag Processor are typically more performant as they need less processing. However, as far as CiviForm goes the practical difference is going to be negligible.

## Other

### Why Skip First and Last Events

Typically when looping through events to process children you want to skip the first and last items in the loop as they are the opening and closing elements that you are already processing.

### Why Loop Backwards

Thymeleaf's handles events via positional index. So when looping over children if something is removed or added the positioning is now different. You could handle calculating the position number, but that can get complicated. It's often recommended to process elements backwards to avoid needing to worry about the shifting index.

An alternative is to do a forward pass to extract needed information into a custom data modal, and build up a new IModal instance. This works better when building replacements to complex element structures and is how most of the `views.tags.*ModelProcessor`'s do it. 

### Why no Custom Attribute Processors

Haven't need any yet.

### Code Completion

IntelliJ can use custom xsd's in order to provide code completion hints for custom elements. The plumbing is in place so new ones just need to be created under the [server/schemas](https://github.com/civiform/civiform/tree/main/server/schemas) folder and linked to in [cf-schema-root.xsd](https://github.com/civiform/civiform/blob/main/server/schemas/cf-schema-root.xsd)