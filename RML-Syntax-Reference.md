# RML Syntax Reference
## Principles
There is only one key to a good generative AI system: **simplicity**. Make every prompt simple. Divide the task into small pieces and solve them one by one. Put the difficult logic into the code but not the model.

When you are using Rosemary, always remember the following principles:
1. **Keep everything simple.** The simpler the task, the better the result. Just like a human.
2. **Separate the logic and the prompt.** When someone else reads your code, they should understand the logic without reading the prompt, and vice versa.
3. **Choose generality over specificity.** Some model does better job on some tasks, but you should always allow the change happen.

## Basic Syntax

The basic syntax of RML is similar to HTML or XML. It is a tree structure with tags and attributes. Without special notes, the names are case-insensitive. Considering the flexibility of the language, it is more close to HTML rather than XML. 

Here, we will only cover the main differences between RML and HTML. For the common syntax, you can refer to the [HTML documentation](https://developer.mozilla.org/en-US/docs/Web/HTML).

1. **Top-level tag**. No top-level tag is needed for an RML file. You can consider that the whole file is wrapped in a `rosemary` tag. If you prefer an explicit tag, you can put all your code in a `corolla` tag with a specific name.
2. **Escape characters**. There are only `<`, `>`, `{` and `}` that need to be escaped. Instead of using tedious `&lt;`, you can use `<<`, `>>`, `{{` and `}}` to present them respectively. Remember that you only need to escape them in the text content, not in the attribute value.
3. **Close tags**. You can omit the close tag if the tag has no children. For example, `<tag></tag>` can be written as `<tag/>`. However, you should always not omit the slash (`/`) even if the tag is designed to be an empty one. For example, only `<br/>` is allowed.

## Comments
The comment in RML is similar to HTML. You can use `<!-- -->` to wrap the comment. The comment can be placed anywhere in the file.

```HTML
<!-- This is a comment -->
<tag>
    <!-- This is 
    a multi-line comment -->
</tag>
```

## Core Tags
### `<import>`
Import another RML file. By default, the imported corollas, petals and templates can directly be referred to in the current file / corolla.
#### Attributes
- `path` (required): The path of the file to import, including the extension. The path is relative to the current file. The only special path is `common`, which refers to the built-in common library.
- `element`: The element list to import. If not given, all the elements in the file will be imported. An element can be a corolla, a petal or a template. You can use full name to indicate an element in a corolla. Multiple elements should be separated by commas (`,`).
- `as`: The alias of the imported file or element. If no `element` is given, all the imported elements will be put into a corolla named by the alias, and the corolla will be put into current namespace. If `element` is given, the elements will be put into the current namespace with the aliases respectively. In this case, a list of aliases should be given, separated by commas (`,`).

#### Use Cases
Suppose there has been a file named `a.rml` with the following content:
```HTML
<template name="t"/>
<corolla name="b">
    <template name="t"/>
</corolla>
```
And the current file is `c.rml`:
```HTML
<import path="a.rml"/> <!-- namespace: [t, b] -->
<import path="a.rml" as="a"/> <!-- namespace: [a] (a.t, a.b can be used) -->
<import path="a.rml" element="t"/> <!-- namespace: [t] -->
<import path="a.rml" element="t" as="t1"/> <!-- namespace: [t1] -->
<import path="a.rml" element="t,b" as="t1,b1"/> <!-- namespace: [t1, b1] -->
<import path="a.rml" element="b.t"/> <!-- namespace: [t] (=b.t in a) -->
<import path="a.rml" element="b.t" as="t1"/> <!-- namespace: [t1] -->
```


### `<corolla>`
Define a corolla. A corolla is a collection of corollas, petals and templates.
#### Attributes
- `name` (required): The name of the corolla. The name is case-insensitive. The naming rule is the same as the tag name: no space, no special characters except for `-` and `_`, and different from the reserved tags.

When a petal or a template is used, you can call it with the corolla name and the petal / template name separated by a dot. For example, if you have a petal named `greet` in a corolla named `gpt`, you can call it with `gpt.greet`.

### `<petal>`
Define a petal. A petal is a function that can be called in the code. A petal must have one formatter and not more than one parser.
#### Attributes
- `name` (required): The name of the petal. The name is case-insensitive. There is no special constraint on the naming rule.
- `param`: The parameter list of the petal function, separated by commas. The parameter name should be a valid Python variable name. It is possible but not recommended to use the same name as the reserved keywords in Python or Rosemary.
- `var` (deprecated): Alias of the `param` attribute. Will be removed in the future.
- `target`: The name of the target object for the parser to put the extracted data in. This variable will only become available in parser but not in the formatter. It will also be the final return value of the function. If not given, the function will always return `None`. The naming rule is the same as the parameter list.
- `model_name`: The default model name of the petal. This will be overridden by the `model_name` parameter in the decorator or the function call.

### `<formatter>`
Define a formatter. The formatter defines how the input parameters of the function will be formatted before into the prompt.

The text content inside a formatter will be directly put into the prompt. If a `{` `}` pair occurs in the text, the content inside will be treated as a Python expression and will be evaluated. Only the variable names defined in the petal, with some built-in functions in Python, can be used in the expression. For example:

```HTML
<formatter>
    The length of the text is {len(text)}.
</formatter>
```

will generate a prompt similar to `f'The length of the text is {len(text)}.'` in Python.

### `<parser>`
Define a parser. The parser defines how the output of the AI model will be processed.


The parser works like a regular expression. It will try to match the text patterns defined with the AI model response. A `{` `}` pair in the parser will be treated as `.*` in the regular expression, i.e., it will match any text. And the content inside the pair will be executed as a Python code, with a special variable `__` which stores the matched text. For example:

```HTML
<parser>
    Hello, {result = __}!
</parser>
```
will match responses like "Hello, world!" and store "world" in the `result` variable but will fail to match "Hello, world.".

If only blank characters are in the `{` `}` pair, the matched text will be ignored. This is useful for you to show your "tolerance" to the AI model. For example:

```HTML
<parser>
    {name1 = __}:{}Hello, {name2 = __}!
</parser>
```
will match responses like "Alice:Hello, Bob!" or "Bob:\tHello, Alice!" (a tab is between ":" and "Hello") or even "Alice: It is a good day! Hello, Bob!"

If the parser is omitted in a petal, the received response will be directly returned as the result of the function.

#### Attributes
- `strict`: A boolean expression. If true, the strict mode will be turned on. Normally the parser will ignore the blank characters *between text and python code*. That is, when dueling with "Hello {...}" the parser will match both "Hello world" and "Hello, world", where the latter will match ", world" as the result. With the strict mode turned on, the parser will take that whitespace into account and will fail to match "Hello, world" (it cannot find "Hello "). The default value is false.


### `<template>`
Define a template. A template can be used inside a formatter, a parser or another template to represent some common text pattern between them.

#### Attributes
- `name` (required): The name of the template. The name is case-insensitive. The naming rule is the same as the corolla / petal name.
- `param`: The parameter list of the template, separated by commas. The parameter name should be a valid HTML attribute name. Parameters will be used by the template-user to pass data by attribute.
- `var`: Alias of the `param` attribute. Will be removed in the future.
- `slot`: The slot list of the template, separated by commas. The slot name should be valid tag name. Slots will be used by the template-user to pass data by child-tags.

For example, the following template:

```HTML
<template name="greet" param="name">
    Hello, {name}!
</template>
```

can be used in the formatter like:

```HTML
<formatter>
    <!-- Using the template -->
    <greet name="'Alice'"/>
</formatter>
```
.
Note that the value of `name` will be evaluated as a Python expression, so you should use single quotes to wrap the string.

The next example shows how to use the slot:

```HTML
<template name="greet" param="name" slot="prefix">
    <prefix/>Hello, {name}!
</template>

...

<formatter>
    <!-- Using the template -->
    <greet name="'Alice'">
        <prefix>The user says: </prefix>
    </greet>
</formatter>
```

will result in "The user says: Hello, Alice!" being generated.

The same slot name can be used multiple times in a template. The slot will be replaced by the content passed by the user in the same order. For example:

```HTML
<template name="expand" param="lst" slot="divider">
    {lst[0]}<divider/>{lst[1]}<divider/>{lst[2]}
</template>

...

<formatter>
    <!-- Using the template -->
    <expand lst="[1, 2, 3]">
        <divider>,</divider>
        <divider>;</divider>
    </expand>
</formatter>
```

will result in "1,2;3" being generated.

All the syntax which is possible in a formatter / parser can be used in a slot in the formatter / parser respectively. When the passed slot is used in the template definition, it will always be an empty tag.

#### Infinite Slot
If the name of a slot starts with "*", it will be treated as an infinite slot. The user of the template can pass one tag but the same content will be repeated multiple times. For example:

```HTML
<template name="expand" param="lst" slot="divider">
    {lst[0]}<divider/>{lst[1]}<divider/>{lst[2]}
</template>

...

<formatter>
    <!-- Using the template -->
    <expand lst="[1, 2, 3]">
        <divider>, </divider>
    </expand>
</formatter>
```

will result in "1, 2, 3" being generated.

If multiple slots are passed, the slots will first be used in order, and then the last slot will be repeated.

#### Default Slot
If the name of a slot starts with "@", it will be treated as a default slot. The user of the template can omit the slot tag and the content inside the whole template call will be used as the slot. For example:

```HTML
<template name="expand" param="lst" slot="@divider">
    {lst[0]}<divider/>{lst[1]}<divider/>{lst[2]}
</template>

...

<formatter>
    <!-- Using the template -->
    <expand lst="[1, 2, 3]">, </expand>
</formatter>
```

will show the same result as the previous example. A default slot is always an infinite slot.


## Prompt-generating Tags

### `<br>`
Generate a line break. It is always an empty tag. The line break is always "\n" independent of the platform.

### `<img>`
Insert an image into the prompt. It is always an empty tag.

#### Attributes
- `src`: The URL of the image. Can be a local file path or a web URL. Some models may only support one of them. The local file path is relative to **the current working directory** but not the RML file.
- `src_eval`: The Python expression to evaluate the URL of the image. The expression should return a string. The `src` attribute will be ignored if this attribute is given.

Either `src` or `src_eval` should be given.

### `<if>`
Conditional tag. The content inside the tag will be generated only if the condition is satisfied.

#### Attributes
- `cond` (required): The Python expression to evaluate the condition. The expression should return a boolean value.

### `<for>`
Loop tag. The content inside the tag will be generated multiple times according to the loop.

#### Attributes
- `range`: The range of the loop in following format: `start, end, step`. This will generate the same result as `range(start, end, step)` in Python. Each parameter can be a valid Python expression.
- `in`: The Python expression to evaluate the iterable object. If this attribute is given, the `range` attribute will be ignored.
- `var`: The variable name to store the current value in the loop. The variable name should be a valid Python variable name.
- `try`: A boolean expression. Typically only used in a parser. It indicates whether the parser should stop matching if the loop fails to match. If it is true, the parser will keep match the content inside the loop until it cannot match or the loop ends. See following examples for more details.
- `slot`: The slot name to expand. This type of for tag can only be used in a template. See following examples for more details.

Either `range`, `in` or `slot` should be given.

#### Examples
- For loop generating with `range`:
```HTML
<formatter>
    <for range="1, 4, 1" var="i">
        {i}
    </for>
</formatter>
```
will generate "123".

- For loop generating with `in`:
```HTML
<formatter>
    <for in="[1, 2, 3]" var="i">
        {i}
    </for>
</formatter>
```
The result is the same as the previous example.

- Parsing with `try`:
```HTML
<parser>
    <for range="1, 1000, 1" var="i" try="True">
        {}: {print(__)}<br/>
    </for>
    ...
</parser>
```

will match responses begin with "1: Apple\n2: Banana\n3: Cherry\n" and print "Apple", "Banana" and "Cherry" respectively. without the `try` attribute, the parser will stop and throw an exception, ignoring the rest of the parser.

- Slot expansion in a template:
The so-called "Slot Expansion" is a specified syntax only for the slot which is not an infinite slot. For example:

```HTML
<template name="chat" slot="message">
    <for slot="message">
        <message/><br/>
    </for>
</template>

...

<formatter>
    <!-- Using the template -->
    <chat>
        <message>Hi!</message>
        <message>Hello!</message>
        <message>How are you?</message>
    </chat>
</formatter>
```

will generate "Hi!\nHello!\nHow are you?\n".

However, sometimes we want each slot to have different characteristics. In this case, we can define the parameter of a slot. The next example shows the syntax:

```HTML
<template name="chat" slot="message(name)">
    <for slot="message">
        {name}: <message/><br/>
    </for>
</template>

...

<formatter>
    <!-- Using the template -->
    <chat>
        <message name="'Alice'">Hi!</message>
        <message name="'Bob'">Hello!</message>
        <message name="'Alice'">How are you?</message>
    </chat>
</formatter>
```

will generate "Alice: Hi!\nBob: Hello!\nAlice: How are you?\n".

If you want to repetitively use an infinite slot, just simply use the normal `for` tag with `range` or `in` attribute.

### `<optional>` and `<or>`
The `<optional>` tag is typically only used in a parser. It can contain some `<or>` tags. The parser will try to match the first `<or>` tag in the `<optional>` tag. If it fails, the parser will try the next `<or>` tag, so on and so forth.

If there is no `<or>` tag in the `<optional>` tag, the whole content inside the `<optional>` tag will be treated as in the only `<or>` tag. Other tags like `<for>` or `<if>` can be used in the `<optional>` tag to dynamically generate the `<or>` tags, but the text content out of the `<or>` tags will be ignored.

#### Attributes
- `required`: A boolean expression. If it is true, the parser will fail to match if all the `<or>` tags in the `<optional>` tag fail to match. If it is false, the parser will ignore the `<optional>` tag if all the `<or>` tags fail to match.

#### Examples
```HTML
<parser>
    <optional required>
        <or>
            Hello, {name = __}!
        </or>
        <or>
            Hi, {name = __}!
        </or>
    </optional>
</parser>
```

will match responses like "Hello, Alice!" or "Hi, Bob!". If the response is "Bye, Bob!", the parser will fail to match and throw an exception.

```HTML
<parser>
    <optional>
        Title: {title = __}
    </optional>
    <optional>
        Author: {author = __}
    </optional>
    <optional>
        Publish Date: {date = __}
    </optional>
</parser>
```

will match responses with title, author and publish date given, even if some of them are missing. However, the relative order of the information should be the same. If we need something more flexible, we can use a `<for>` tag:

```HTML
<parser>
    <for range="3" try>
        <optional>
            <or>
                Title: {title = __}
            </or>
            <or>
                Author: {author = __}
            </or>
            <or>
                Publish Date: {date = __}
            </or>
        </optional>
    </for>
</parser>
```

## Raw Data Representation
Sometimes it becomes complicated to represent some special kinds of data in the RML code. For example, a list of dictionaries or a dictionary of lists.
While the only two character pairs that need to be escaped are `{` `}` and `<` `>`, some prompts may need many of them.

For example, you are prompting your model to generate a list of dictionaries. You can write following prompt for showing the example:
```HTML
<message>
    Here is how the output should look like:
    [
        {{'name': 'Alice', 'age': 20}},
        {{'name': 'Bob', 'age': 21}},
        {{'name': 'Charlie', 'age': 22}},
    ]
<message>
```

It is readable, but not convenient especially when you directly copy the data from the code.

Another example is when you want to interact with the model in the XML tag format. For example, you want to prompt the model to generate a XML file with the following content:
```HTML
<message>
    The input will be given in the following format:
    <<users>>
        <<user>>
            <<name>>Alice<</name>>
            <<age>>20<</age>>
        <</user>>
        <<user>>
            <<name>>Bob<</name>>
            <<age>>21<</age>>
        <</user>>
        <<user>>
            <<name>>Charlie<</name>>
            <<age>>22<</age>>
        <</user>>
    <</users>>
<message>
```

If you want to get rid of these duplicated brackets, Rosemary provides a solution for you: the raw data representation.
In any prompt text, the content inside a pair of `[<RAW>[` and `]<RAW>]` will be treated as raw data and will be directly put into the prompt without any modification.

For example, the previous example can be written as:
```HTML
<message>
    Here is how the output should look like: [<RAW>[ [
        {'name': 'Alice', 'age': 20},
        {'name': 'Bob', 'age': 21},
        {'name': 'Charlie', 'age': 22},
    ] ]<RAW>]
```

And the XML example can be written as:
```HTML
<message>
    The input will be given in the following format: [<RAW>[
    <users>
        <user>
            <name>Alice</name>
            <age>20</age>
        </user>
        <user>
            <name>Bob</name>
            <age>21</age>
        </user>
        <user>
            <name>Charlie</name>
            <age>22</age>
        </user>
    </users>]<RAW>]
<message>
```

It is similar to the `<![CDATA[]]>` syntax in XML. We choose this syntax for easy implementation as well as the readability.

Also, it is very easy if you want to escape the `[<RAW>[` and `]<RAW>]` in the prompt. Just use `[<<RAW>>[` and `]<<RAW>>]` respectively.


## Container Tags
The container tags are only used in a formatter. They are used to form the generated content into some specific structure, which will be finally sent to the AI model. You only use them when you want to create your custom generator. If you only use supported AI models, you can ignore them.

### `<list>`
A list container. The content inside the tag will be generated as a list. Only the `<list-item>` tag is allowed inside the `<list>` tag. However, other tags like `<for>` or `<if>` can be used to dynamically generate the `<list-item>` tags.

### `<list-item>`
A list item. The content inside the tag will become an item in the list in the order of appearance.

### `<dict>`
A dictionary container. The content inside the tag will be generated as a dictionary. Only the `<dict-item>` tag is allowed inside the `<dict>` tag. However, other tags like `<for>` or `<if>` can be used to dynamically generate the `<dict-item>` tags.

### `<dict-item>`
A dictionary item. The content inside the tag will become the value in the dictionary.

#### Attributes
- `key`: The key of the dictionary item.
- `key_eval`: The Python expression to evaluate the key of the dictionary item. The `key` attribute will be ignored if this attribute is given.
