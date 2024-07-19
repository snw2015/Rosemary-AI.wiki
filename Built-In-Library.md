# Built-in "Common" Library

The "Common" library is a built-in library that provides a set of common templates that can be used in various scenarios. This includes templates for specific model provider APIs, such as OpenAI's or Anthropic's, along with other general-purpose templates.

> The "Common" library is still under development. The templates shown below may be changed in the future.

## Importing Templates

To use the "Common" library, you need to import it first, by passing special name `common` to the `path` attribute in the `<import>` tag.

```HTML
<import path="common" name="common"/>
```

## Templates For Models
### `<gpt.chat>`

Generate chat messages for chat-completion models, such as GPT (GPT-3.5 or later) or Claude.

#### Attributes

- `max_tokens`: The maximum number of tokens to generate. The default value varies depending on the models.
- `temperature`: The temperature of the sampling. For now, please insure the value is within the range that the model provider supports.
- `timeout`: The maximum time to wait for the model to generate the response (in seconds).

#### Slots

- `message(role)`: The message to be sent to the model. The `role` attribute is required to specify the role of the message. For most models, the role should be either `'user'`, `'assisstant'` or `'system'`.

#### Example

```HTML
<petal name="define" param="obj">
    <formatter>
        <gpt.chat max_tokens="50" temperature="0.7" timeout="10">
            <message role="'system'">
                Answer the user's question concisely and directly, without detailed explanations.
            </message>
            <message role="'user'">
                What is {obj}?
            </message>
        </gpt.chat>
    </formatter>
</petal>
```

### `<gpt.image.generate>`

Generate image from a text prompt, such as DALL-E or Stable-Diffusion (Provider APIs).

#### Example

#### Attributes

- `quality`: The quality of the image.
- `size`: The size of the image.
- `style`: The style of the image.

Note that different models may have different supported values and default values for these attributes.

#### Slots

- `@prompt`: The text prompt for the image generation.

```HTML
<petal name="create_photo" target="result" param="object_name">
    <formatter>
        <gpt.image.generate quality="'standard'" size="'1024x1024'" style="'natural'">
            Create a picture of only {object_name}.
        </gpt.image.generate>
    </formatter>
</petal>
```
