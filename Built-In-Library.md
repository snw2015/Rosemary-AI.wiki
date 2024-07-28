# Built-in "Common" Library

The "Common" library is a built-in library that provides a set of common templates that can be used in various
scenarios. This includes templates for specific model provider APIs, such as OpenAI's or Anthropic's, along with other
general-purpose templates.

> The "Common" library is still under development. The templates shown below may be changed in the future.

## Importing Templates

To use the "Common" library, you need to import it first, by passing special name `common` to the `path` attribute in
the `<import>` tag.

```HTML
<import path="common" name="common"/>
```

## Templates For Models
Note that for all the models listed below, some frequently-used options can be set by passing attributes to the template.

Most other model-dependent options can be set by passing an `options` argument to the `petal` decorator or when using the function. For example:

```python
# GPT API will be used
@petal('a', 'define', options={"seed": 1})
def define():
    pass

print(define(options={"top_p": 0.4}))
```

### `<text.chat>`

Generate chat messages for chat-completion models, such as GPT (GPT-3.5 or later) or Claude. The return value will be a
string which can be processed in a `<parser>`.

#### Supported Models

| Provider  | Model                 |
|-----------|-----------------------|
| OpenAI    | GPT-3.5 Turbo         |
| OpenAI    | GPT-4                 |
| OpenAI    | GPT-4 Turbo           |
| OpenAI    | GPT-4o                |
| OpenAI    | GPT-4o-mini           |
| Anthropic | Claude-3 Haiku        |
| Anthropic | Claude-3 Sonnet       |
| Anthropic | Claude-3 Opus         |
| Anthropic | Claude-3.5 Sonnet     |
| Cohere    | Command-r Plus        |
| Cohere    | Command-r             |
| Cohere    | Command               |
| Cohere    | Command Nightly       |
| Cohere    | Command Light         |
| Cohere    | Command Light Nightly |

#### Attributes

- `max_tokens`: The maximum number of tokens to generate. The default value varies depending on the models.
- `temperature`: The temperature of the sampling. For now, please insure the value is within the range that the model
  provider supports.
- `timeout`: ***Deprecated* (This attribute will be removed in the future. Use `timeout` parameter in Python code instead)** The maximum time to wait for the model to generate the response (in seconds).

#### Slots

- `message(role)`: The message to be sent to the model. The `role` attribute is required to specify the role of the
  message. For most models, the role should be either `'user'`, `'assisstant'` or `'system'`.

#### Example

```HTML

<petal name="define" param="obj">
    <formatter>
        <text.chat max_tokens="50" temperature="0.7" timeout="10">
            <message role="'system'">
                Answer the user's question concisely and directly, without detailed explanations.
            </message>
            <message role="'user'">
                What is {obj}?
            </message>
        </text.chat>
    </formatter>
</petal>
```

### `<gpt.chat>`

*Deprecated.* This is an alias of `<text.chat>`.

### `<text.embedding>`

Generate embeddings for text.

#### Supported Models

| Provider  | Model             |
|-----------|-------------------|
| OpenAI    | Embedding 3 Small |
| OpenAI    | Embedding 3 Large |
| OpenAI    | Embedding Ada 002 |

#### Attributes

- `dimensions`: The dimensions of the embedding vector. The default value varies depending on the models.

### `<image.dall-e>`

Generate image from a text prompt using DALL-E models. The return value will be a string of the image URL.

#### Supported Models

| Provider | Model    |
|----------|----------|
| OpenAI   | DALL-E 3 |
| OpenAI   | DALL-E 2 |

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
        <image.dall-e quality="'standard'" size="'1024x1024'" style="'natural'">
            Create a picture of only {object_name}.
        </image.dall-e>
    </formatter>
</petal>
```

### `<gpt.image.generate>`

*Deprecated.* This is an alias of `<image.dall-e>`.

### `<image.sd-v1>`

Generate image from a text prompt using Stability's v1 APIs. The return value will be the bytes of the image file.

### Supported Models

| Provider  | Model                 |
|-----------|-----------------------|
| Stability | Stable Diffusion XL   |
| Stability | Stable Diffusion 1.6  |
| Stability | Stable Diffusion Beta |

#### Attributes

- `height`: The height of the image.
- `weight`: The weight of the image.
- `style_preset`: The style preset of the image.

Refer to
the [official documentation](https://platform.stability.ai/docs/api-reference#tag/SDXL-and-SD1.6/operation/textToImage)
of Stability for the supported values and default values of these attributes.

#### Slots

- `prompt(weight)`: The text prompts for the image generation, each prompt can have a weight (in range \[-1, 1\])
  attached to it.

#### Example

```HTML

<petal name="sd-v1-image-gen" param="object_name">
    <formatter>
        <image.sd-v1 height="320" width="320" style_preset="'pixel-art'">
            <prompt>
                {object_name}
            </prompt>
            <prompt weight="-0.2">
                cartoon
            </prompt>
            <prompt weight="0.3">
                video game
            </prompt>
            <prompt weight="0.7">
                cute
            </prompt>
        </image.sd-v1>
    </formatter>
</petal>
```

### `<image.sd-v2>`

Generate image from a text prompt using Stability's v2 APIs. The return value will be the bytes of the image file.

### Supported Models

| Provider  | Model                          |
|-----------|--------------------------------|
| Stability | Stable Diffusion Ultra         |
| Stability | Stable Diffusion Core          |
| Stability | Stable Diffusion 3 Large       |
| Stability | Stable Diffusion 3 Large Turbo |
| Stability | Stable Diffusion 3 Medium      |

#### Attributes

negative_prompt, aspect_ratio, output_format

- `negative_prompt`: The negative prompt for the image generation.
- `aspect_ratio`: The aspect ratio of the image.
- `output_format`: The output format of the image file ("png", "jpeg" or "webp").

Refer to the [official documentation](https://platform.stability.ai/docs/api-reference#tag/Generate) of Stability for
the supported values and default values of these attributes.

#### Slots

- `@prompt`: The text prompt for the image generation.

#### Example

```HTML

<petal name="sd-image-gen" param="object_name">
    <formatter>
        <image.sd-v2>
            Create a picture of a {object_name}.
        </image.sd-v2>
    </formatter>
</petal>
```

