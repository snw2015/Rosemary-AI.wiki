# The Chatting Simulator: A Complete Example
This example demonstrates how to use Rosemary to simulate a playground for AIs to chat with each other.
> The following example requires a valid OpenAI API key. If you don't have one, sign up and get one on the [OpenAI website](https://beta.openai.com/signup/). You can also modify some code to use other AI services, but this will not be covered here.

## Introduction
In this example, we attempt to create an environment where some "Chatters" can chat with each other. The interesting part is that the "Chatters" are not real people, but AI models. Each "Chatter" has its own name and background information, and we can choose to let them chat with each other in a specific topic.

To achieve this idea, we will first consider how to build such a system *without* AI models. We just leave the part of message generating by AI as an unimplemented function. After we build the whole system, we can then think about how to implement the AI part by Rosemary.

## The Chatter Class
The first step is to create the class of `Chatter`. Each chatter has a name and a description of its background. A chatter will also have a "memory" to store the conversation history.

```python
class Chatter:
    def __init__(self, name, description):
        self.name = name
        self.description = description
        self.history = []
```

Since they are chatters, they also need a method `talk_to` to talk to someone else. The process will be like this:
1. Generate a message based on the topic, history and the target it is talking to.
2. Append the message to the history.
3. Send the message to the target. 

The first step, however, seems need to be done by our AI friends. So we just leave it as an unimplemented function and write the other part:

```python
def generate_message(self, to, topic):
    pass

def talk_to(self, to, topic):
    message = self.generate_message(to, topic)
    self.history.append((self.name, message))
    to.receive(self.name, message)
```

Even if we have not implemented the `generate_message` function now, we decided that it should take another `Chatter` and a topic string as input and output a message string. That will help us design our RML template later.

> [!Note]
> You can add type hints to a petal if you want. Rosemary will check the type of the arguments and return value to ensure the consistency between the Python code and the RML template. However, not all types are supported yet (mainly the forward reference types).

Finally, as we can see from the `talk_to` method, each `Chatter` should have a `receive` method to receive messages from others:

```python
def receive(self, from_, message):
    self.history.append((from_.name, message))
```

### Use The Chatter Class
The main part of the program is rather simple. We just create two Chatters and let them chat with each other several times:

```python
N = 5

alice = Chatter('Alice', 'a smart girl who is good at Math and Science')
bob = Chatter('Bob', 'a naughty boy who likes playing games')
topic = 'chess'

for _ in range(N):
    alice.talk_to(to=bob, topic=topic)
    print(bob.history[-1])
    bob.talk_to(to=alice, topic=topic)
    print(alice.history[-1])
```

The message will be output each time they talk.


## Write RML
Finally, we come to the most important part of this example: how to implement the `generate_message` function by Rosemary. First, create a new file `chat.rml` in the same directory as the Python script. A typical RML file include some 'petals', each petal is for one function. In this case, only one petal is needed: 

```html
<import path="common"/>

<petal name="generate" param="to, topic" target="result">
</petal>
```

The `import` tag import some common templates we will find useful later. The `petal` tag defines a function `say` that takes two arguments `to` and `topic`. The `target` attribute will be used later to specify the return value of the function.

Each petal can contain a formatter and a parser. The formatter is used to generate prompts from the arguments. This time, the input prompts should be generated as the form a GPT AI model can understand, so we will use a template form the built-in `common` library. Add following code inside the `petal` tag:

```html
<formatter>
    <text.chat>
        <message role="'user'">
            
        </message>
    </text.chat>
</formatter>
```

Now, we need to think what the prompt should be like. At the beginning, we tell the model the basic information about the two talkers and the topic:

```html
<message role="'user'">
    You are {self.name}, {self.description}.
    You are talking to {to.name}, {to.description}.
    You are talking about {topic}.
</message>
```

But wait, what if the user forget to give us a topic, or it is an empty string? The output prompt will become something like 'You are talking about .' which is weird. We can use a `if` tag to handle this situation:

```html
<message role="'user'">
    You are {self.name}, {self.description}.
    You are talking to {to.name}, {to.description}.
    <if condition="topic">
        You are talking about {topic}.
    </if>
</message>
```

Now the sentence about the topic will only be output when the topic is not empty.

Next, we need to add the conversation history to the prompt. We can use a loop to iterate over the history list and output each message:

```html
<message role="'user'">
    ...
    <for var="message" in="self.history">
        {message[0]}: {message[1]}
    </for>
</message>
```

Each element of `history` in the Python class we defined is a tuple of two elements: the name of the talker and the message. We can use `message[0]` to get the name and `message[1]` to get the message.

We want a different behavior when the history is empty. We can use the `if` tag again, but this time twice: one for the empty history and one for the non-empty history:

```html
<message role="'user'">
    ...
    <if cond="not self.history">
        Generate the first sentence you want to talk to {to.name}.
    </if>
    <if cond="self.history">
        This is the conversation history between you and {to.name}:
        <for var="dialogue" in="self.history">
            {dialogue[0]}: {dialogue[1]}
        </for>
    </if>
</message>
```

There is no `else` tag in Rosemary: all you need to do is just another `if` tag.

Finally, if you are familiar with prompt engineering, you may know that it is important to specify the format of the output. This will be the last part of our formatter:

```html
<message role="'user'">
    ...
    Write down the next sentence you want to say to {to.name} in the following format:
    YOUR_NAME: YOUR_SENTENCE
    For example:
    Alice: Hello, how do you do?
    Keep your answer in one line and not over 40 words.
</message>
```

We will keep it simple this time. Just clearly tell the model what you want it to do.

### The Parser

Indeed, the `parser` might be redundant in this case, since you can just force the model only to output the message and treat it as the return value. But we will use the format we defined above to just showcase how to use a `parser`.

If the model follows the above format properly, the result will be a string like: 'Alice: Hello.' However, we find that we only need the part after the colon as the return value. That is what a `parser` for: extract desired information from the raw output.

The `parser` used in this case is simple. Add following code into the `petal`:

```html
<parser>
    {}: {result = __}
</parser>
```

Some explanation is needed here. A `parser` works like a regular expression. It tries its best to match the response from the model to the pattern you gives to it. In this case, the "pattern" is "|someone's name|: |some message|". We put an empty pair of braces at the place where the name is, which means that we will just ignore it. 

For the later one, we actually write a Python program to be executed. The `result` variable will be assigned the value of `__`. The `__` is a special variable in Rosemary that represents the part it matches, i.e., the "|some message|" part. As a result, the `result` variable will be assigned the message part of the response.

Finally, remember the `target` attribute we set in the `petal` tag? The `result` variable will be the return value of the function. Therefore, the function will ultimately return the message part of the response.

## Bind The Petal To The Function
The final part is to make the function we defined in Python to be bound to the petal we defined in RML. To achieve this, first import the `rosemary` module and load the RML file:

```python
from rosemary_ai import load, petal

load('chat', 'chat.rml')
```

The `load` function loads the RML file and store the petal in a namespace called `'chat'`. You can now use the petals defined in that file wherever in your project.

Next, add a decorator before the `generate_message` function:

```python
@petal('chat', 'generate', model_name='gpt-4o-m')
def generate_message(self, to, topic):
    pass
```

The `petal` decorator takes four arguments:
1. `'chat'` indicates the namespace we defined in the `load` function.
2. `'generate'` is the name of the petal we defined in the RML file.
3. `model_name` defines the name of the model we want to use. In this case, we use the GPT-4o mini model since 3.5 will sometimes return some hallucinations (they will still chat happily, though).

## Run The Program

That's it! Now you can run the Python script and see the two chatters chat with each other! 

Here is an example of possible output:
```
('Alice', "Hey Bob, have you ever tried playing chess? It's an amazing game of strategy and skill!")
('Bob', "Yeah, I've tried it a few times, but I always end up just moving pieces around randomly. Got any tips to help me actually get better at it?")
('Alice', 'Sure, Bob! Start by controlling the center of the board with your pawns, develop your knights and bishops early, and try to keep your king safe by castling.')
('Bob', "Thanks, Alice! I'll give that a try. Do you have a favorite opening move or strategy you like to use?")
('Alice', 'I like using the Italian Game as my opening move because it helps develop pieces quickly and control the center.')
('Bob', 'That sounds interesting, Alice! What exactly is the Italian Game? Can you show me a few opening moves from it?')
('Alice', 'Sure, Bob! The Italian Game usually starts with 1. e4 e5 2. Nf3 Nc6 3. Bc4. This positions your pieces to control the center and prepare for future moves.')
('Bob', "Wow, that looks pretty cool! What's your favorite part about the Italian Game, Alice?")
('Alice', 'My favorite part about the Italian Game is how flexible it is; you can easily transition into various strategies depending on how your opponent responds.')
('Bob', 'Thanks, Alice! Do you have any favorite traps or sneaky tactics I should know about in the Italian Game?')
```

It seems they are having fun at sharing the ideas about chess. Ugh, I think they are actually better than me at this game...

If problems occurred, check if you installed the latest version of Rosemary and the OpenAI API key is valid. It should also be helpful to check if your code is identical to the code given below.

## Full Code

`main.py`:
```python
from rosemary_ai import load, petal

load('chat', 'chat.rml')


class Chatter:
    def __init__(self, name, description):
        self.history = []
        self.name = name
        self.description = description

    @petal('chat', 'generate', model_name='gpt-4o-m')
    def generate_message(self, to, topic):
        pass

    def talk_to(self, to, topic):
        message = self.generate_message(to, topic)
        self.history.append((self.name, message))
        to.receive(speaker_name=self.name, message=message)

    def receive(self, speaker_name, message):
        self.history.append((speaker_name, message))


alice = Chatter('Alice', 'a smart girl who is good at Math and Science')
bob = Chatter('Bob', 'a naughty boy who likes playing games')
topic = "chess"
N = 5

for _ in range(N):
    alice.talk_to(to=bob, topic=topic)
    print(bob.history[-1])
    bob.talk_to(to=alice, topic=topic)
    print(alice.history[-1])
```

`chat.rml`:
```html
<import path="common"/>

<petal name="generate" param="to, topic" target="result">
    <formatter>
        <text.chat>
            <message role="'user'">
                You are {self.name}, {self.description}.
                You are talking to {to.name}, {to.description}.
                <if cond="topic">
                    You are talking about {topic}.
                </if>
                <if cond="not self.history">
                    Generate the first sentence you want to talk to {to.name}.
                </if>
                <if cond="self.history">
                    This is the conversation history between you and {to.name}:
                    <for var="dialogue" in="self.history">
                        {dialogue[0]}: {dialogue[1]}
                    </for>
                </if>
                Write down the next sentence you want to say to {to.name} in the following format:
                YOUR_NAME: YOUR_SENTENCE
                For example:
                Alice: Hello, how do you do?
                Keep your answer in one line and not over 40 words.
            </message>
        </text.chat>
    </formatter>

    <parser>
        {}: {result = __}
    </parser>
</petal>
```

## What's Next?
You may also be interested in a more complex example [Infinite Chatbot](https://github.com/snw2015/Rosemary-AI/wiki/Infinite-Chatbot). This example also demonstrates the asynchronous feature of Rosemary.

You can also check the [API Reference](https://github.com/snw2015/Rosemary-AI/wiki/API-Reference) and [RML Syntax](https://github.com/snw2015/Rosemary-AI/wiki/RML-Syntax-Reference) for more information about Rosemary.
