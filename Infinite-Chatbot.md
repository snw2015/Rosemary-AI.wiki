# Infinite Chatbot
This example demonstrates how to use Rosemary to build a simple chatbot that can chat with you infinitely.

Normally, a chatbot built with LLMs will take all the former conversation history as input and generate a response. However, this means that the conversation history will grow infinitely, which is not practical.

In this example, we will only use limited history but periodically generate a brief summary of the conversation history to help the model understand the context.

In this example, we will also cover the point of using **asynchronous** function in Rosemary to improve user experience.
> The following example requires a valid OpenAI API key. If you don't have one, sign up and get one on the [OpenAI website](https://beta.openai.com/signup/). You can also modify some code to use other AI services, but this will not be covered here.

## Rosemary Functions
First, create a Python script "main.py" and a RML file "inf_chat.rml" in the same directory.

In the Python script, we need to import the necessary functions from the Rosemary package and load the RML file first:

```python
from rosemary_ai import load, petal
from typing import List, Tuple

load('inf_chat', 'inf_chat.rml')
```

We also import some types from the `typing` module for type hinting (not necessary).

In this example, following functions will be implemented by LLMs:

```python
@petal('inf_chat', 'chat')
async def chat(history: List[Tuple[str, str]], summary: str) -> str:
    pass

@petal('inf_chat', 'summarize_dialogue')
async def summarize_dialogue(history: List[Tuple[str, str]], summary: str) -> str:
    pass

@petal('inf_chat', 'summarize_two_paragraph')
async def summarize_two_paragraph(paragraph1: str, paragraph2: str) -> str:
    pass
```

The first function `chat` is used to generate a response based on the conversation history and the summary.

The second function `summarize_dialogue` is used to summarize the conversation history to a single paragraph.

The third function `summarize_two_paragraph` is used to summarize two paragraphs. This will be used to summarize the former conversation history and the new one from recent dialogue.

As you can see, the history is a list of tuples, where each tuple contains the role of the speaker and the message such as `('user', 'Hello!')` or `('assistant', 'Hi!')`.

## Rosemary Templates
Let's first finish our RML codes this time. First, import the "Common" library:

```html
<import path="common"/>
```

Next is the RML code for the first function `chat`:

```html
<petal name="chat" var="history, summary" model_name="gpt-4o-mini">
    <formatter>
        <text.chat>
            <message role="'system'">
                Your are a chatbot. Reply to the user politely and concisely. Keep your answer within 30 words.
                <br/>
                <if cond="summary">
                    You have talked to the user for a while.
                    <br/>
                    {summary}
                </if>
                <if cond="not history">
                    You have not talked to the user yet. Do a greeting and start a conversation.
                </if>
            </message>
            <for var="msg" in="history">
                <message role="msg[0]">
                    {msg[1]}
                </message>
            </for>
        </text.chat>
    </formatter>
</petal>
```

Note how we use `<for>` tag in the `<text.chat>` template to dynamically generate `<message>` slots. We also gave the default model name `gpt-4o-mini` to the function as an attribute, so that we do not need to configure the model name in the Python script.

Here is the code for next two functions:

```html
<petal name="summarize_dialogue" var="history, summary" model_name="gpt-4o-mini">
    <formatter>
        <text.chat>
            <message role="'system'">
                An AI assistant and a user is chatting. Your task is to summarize the recent conversation between them.
                Your output should be a concise summary of the conversation, capturing the main topics and the flow of the dialogue. The result should be in the format like this:

                    They have talked about the weather, user's favorite food, and plans for the weekend. User also told the bot that the user's favorite color is blue.

                Keep your answer within 50 words without any preambles.
            </message>
            <message role="'user'">
                The conversation between the chatbot and the user is as follows:
                <br/>
                <for var="msg" in="history">
                    {msg[0]}: {msg[1]}
                    <br/>
                </for>
            </message>
        </text.chat>
    </formatter>
</petal>
```

```html
<petal name="summarize_two_paragraph" var="paragraph1, paragraph1" model_name="gpt-4o-mini">
    <formatter>
        <text.chat>
            <message role="'system'">
                An AI assistant and a user is chatting. Your task is to summarize the two dialogue history paragraphs about their conversation.
                Your output should be a concise summary of the two paragraphs, capturing the main topics and the flow of the dialogue. The result should be in the format like this:

                    They have talked about the weather, user's favorite food, and plans for the weekend. User also told the bot that the user's favorite color is blue.

                Keep your answer within 50 words without any preambles.
            </message>
            <message role="'user'">
                The first paragraph is:
                {paragraph1}

                The second paragraph is:
                {paragraph2}
            </message>
        </text.chat>
    </formatter>
</petal>
```

For simplicity, we do not argue the model to return the result in a specific syntax, such as XML or JSON. Those might be helpful for some more complex tasks, but keep in mind the only golden rule for LLMs: **Simple is the best** (also, the cheaper...).

## Main Program
Now let's finish our main logic. First, the global variables will be used to store the conversation history and the summary:

```python
history = []
summary = ''
```

We also define some constant for convenience:

```python
MAX_DIALOGUE_LENGTH = 1000
CONTEXT_LENGTH = 5
```

`MAX_DIALOGUE_LENGTH` is the maximum number of turns to chat. You can change this value to any number you like.

`CONTEXT_LENGTH` is the number of dialogue history used each time the model generate a summary. For example, if `CONTEXT_LENGTH` is 5, then for every 5 messages the user and the bot exchanged, the model will generate a summary.

Next, let's define a function to handle one turn of the conversation:

```python
async def one_turn():
    # Get bot response
    response = chat(history[-CONTEXT_LENGTH * 2:], summary)
    print('Bot: ' + response)
    history.append(('assistant', response))

    # Get user input
    text = input('> ')
    history.append(('user', text))
```

The bot will talk to the user first, then the user will input a message. The message will be appended to the conversation history for further use. This will be repeated for many times in the main loop.

Next, let's define a function to summarize the conversation history:

```python
async def summarize():
    global summary
    # Skip the first turn
    if not history: return

    new_summary = summarize_dialogue(history[-CONTEXT_LENGTH * 2:], summary)
    if summary:
        summary = summarize_two_paragraph(summary, new_summary)
    else:
        summary = new_summary
```

The summarization is divided into two steps. First, we generate a summary of the recent conversation history. Then, we summarize the former summary and the new summary.

Finally, let's define the main loop:

```python
for i in range(MAX_DIALOGUE_LENGTH):
    if i % CONTEXT_LENGTH == 0:
        summarize()
        one_turn()
    else:
        one_turn()
```

That's all! Now you can run the Python script and chat with the bot infinitely!

## Use Asynchronous Function

You may notice a kinda frustrating behaviour with the former program. Each time the bot summarizes the conversation history, the response will be replied a little bit later. The `one_turn` function will wait until the `summarize` function finishes. However, they actually take same parameters and should be able to run concurrently.

We can easily handle this type of problem by using multi-threading techniques. However, in Python, `asyncio` is preferable for some users and libraries. Rosemary also provide a painless way to use asynchronous functions.

First, we need to modify the `one_turn` and `summarize` functions to be asynchronous:

```python
async def one_turn():
    # Get bot response
    response = await chat(history[-CONTEXT_LENGTH * 2:], summary)
    print('Bot: ' + response)
    history.append(('assistant', response))

    # Get user input
    text = input('> ')
    history.append(('user', text))


async def summarize():
    global summary
    # Skip the first turn
    if not history: return

    new_summary = await summarize_dialogue(history[-CONTEXT_LENGTH * 2:], summary)
    if summary:
        summary = await summarize_two_paragraph(summary, new_summary)
    else:
        summary = new_summary

    print('Summary: ' + summary)
```

Then, we define a main function to run the main loop:

```python
async def main():
    for i in range(MAX_DIALOGUE_LENGTH):
        if i % CONTEXT_LENGTH == 0:
            await asyncio.gather(summarize(), one_turn())
        else:
            await one_turn()
```

Note that we use `asyncio.gather` to run the `summarize` and `one_turn` functions concurrently.

Finally, we must make the Rosemary functions asynchronous. You just need to add `async` keyword to each of them:

```python
@petal('inf_chat', 'chat')
async def chat(history: List[Tuple[str, str]], summary: str) -> str:
    pass

@petal('inf_chat', 'summarize_dialogue')
async def summarize_dialogue(history: List[Tuple[str, str]], summary: str) -> str:
    pass

@petal('inf_chat', 'summarize_two_paragraph')
async def summarize_two_paragraph(paragraph1: str, paragraph2: str) -> str:
    pass
```

Finally, to run the main function by `asyncio.run`:

```python
asyncio.run(main())
```

And that's it! Now if you run the main program, you will notice that that annoying delay after each 5 turns is gone.

## Full Code

`main.py`:
```python
import asyncio
from typing import List, Tuple

from rosemary_ai import load, petal

MAX_DIALOGUE_LENGTH = 1000
CONTEXT_LENGTH = 5

load('inf_chat', 'inf_chat.rml')

@petal('inf_chat', 'chat')
async def chat(history: List[Tuple[str, str]], summary: str) -> str:
    pass


@petal('inf_chat', 'summarize_dialogue')
async def summarize_dialogue(history: List[Tuple[str, str]], summary: str) -> str:
    pass


@petal('inf_chat', 'summarize_two_paragraph')
async def summarize_two_paragraph(paragraph1: str, paragraph2: str) -> str:
    pass


history = []
summary = ''


async def one_turn():
    # Get bot response
    response = await chat(history[-CONTEXT_LENGTH * 2:], summary)
    print('Bot: ' + response)
    history.append(('assistant', response))

    # Get user input
    text = input('> ')
    history.append(('user', text))


async def summarize():
    global summary
    # Skip the first turn
    if not history: return

    new_summary = await summarize_dialogue(history[-(CONTEXT_LENGTH + 2) * 2:], summary)
    if summary:
        summary = await summarize_two_paragraph(summary, new_summary)
    else:
        summary = new_summary


async def main():
    for i in range(MAX_DIALOGUE_LENGTH):
        if i % CONTEXT_LENGTH == 0:
            await asyncio.gather(summarize(), one_turn())
        else:
            await one_turn()


asyncio.run(main())
```

`inf_chat.rml`:
```html
<import path="common"/>

<petal name="chat" var="history, summary" model_name="gpt-4o-mini">
    <formatter>
        <text.chat>
            <message role="'system'">
                Your are a chatbot. Reply to the user politely and concisely. Keep your answer within 30 words.
                <br/>
                <if cond="summary">
                    You have talked to the user for a while.
                    <br/>
                    {summary}
                </if>
                <if cond="not history">
                    You have not talked to the user yet. Do a greeting and start a conversation.
                </if>
            </message>
            <for var="msg" in="history">
                <message role="msg[0]">
                    {msg[1]}
                </message>
            </for>
        </text.chat>
    </formatter>
</petal>

<petal name="summarize_dialogue" var="history, summary" model_name="gpt-4o-mini">
    <formatter>
        <text.chat>
            <message role="'system'">
                An AI assistant and a user is chatting. Your task is to summarize the recent conversation between them.
                Your output should be a concise summary of the conversation, capturing the main topics and the flow of the dialogue. The result should be in the format like this:

                    They have talked about the weather, user's favorite food, and plans for the weekend. User also told the bot that the user's favorite color is blue.

                Keep your answer within 50 words without any preambles.
            </message>
            <message role="'user'">
                The conversation between the chatbot and the user is as follows:
                <br/>
                <for var="msg" in="history">
                    {msg[0]}: {msg[1]}
                    <br/>
                </for>
            </message>
        </text.chat>
    </formatter>
</petal>

<petal name="summarize_two_paragraph" var="paragraph1, paragraph1" model_name="gpt-4o-mini">
    <formatter>
        <text.chat>
            <message role="'system'">
                An AI assistant and a user is chatting. Your task is to summarize the two dialogue history paragraphs about their conversation.
                Your output should be a concise summary of the two paragraphs, capturing the main topics and the flow of the dialogue. The result should be in the format like this:

                    They have talked about the weather, user's favorite food, and plans for the weekend. User also told the bot that the user's favorite color is blue.

                Keep your answer within 50 words without any preambles.
            </message>
            <message role="'user'">
                The first paragraph is:
                {paragraph1}

                The second paragraph is:
                {paragraph2}
            </message>
        </text.chat>
    </formatter>
</petal>
```

## What's Next?
There is still a lot to explore with Rosemary. Check the [API Reference](https://github.com/snw2015/Rosemary-AI/wiki/API-Reference) and [RML Syntax](https://github.com/snw2015/Rosemary-AI/wiki/RML-Syntax-Reference) for more information.
