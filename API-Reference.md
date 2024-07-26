# API Reference
## module `rosemary-ai`
### load
```Python
load(name: str, src_path: str) -> None
```
Load the RML codes from specified file path. The loaded RML codes will be stored in the global environment with the specified name, which can be used in petal decorator.

### petal
```Python
petal(rosemary_name: str, function_name: str, stream=False, model_name: str = None, options: Dict[str, Any] = None, api_key: str = None) -> Callable[[Callable], Callable]
```

Make the function a petal. `rosemary_name` is the name of the RML code file set by `name` in the `load` method. `function_name` is the name of the petal in the RML code.

If `stream` is True, the decorated function will return a generator.

`model_name` is the name of the AI model.

`options` is the options for the model. Different models may have different options.

`api_key` will be the default API key for the model. If omitted, the global API key (set by [`set_api_key`](https://github.com/snw2015/Rosemary-AI/wiki/API-Reference#set_api_key) function) will be used. It will also be overridden by the `api_key` parameter in the decorated function.

Example:
```Python
@petal('templates', 'refine', stream=True, model_name='gpt-4o')
def refine(text: str, language: str = 'English') -> Dict[str, str]:
    pass
```
The above code will attach the `refine` petal in the `templates` RML code to the `refine` function. The function will return a generator which finally returns a dictionary.

The parameters and type hints is not necessary, but it is recommended to add them to enable Rosemary's type checking and make code more readable. Moreover, if the parameter list is not given, you must call the function with keyword arguments (e.g. `refine(text='Hello')`).

Following parameters can be used in the decorated function:
- All the parameters defined by `var` attribute in the RML code.
- `target_obj: Any`: The target object for the parser to put the extracted data in. By default, it will be an empty dictionary. It will also be the final return value of the function.
- `model_name: str`: The name of the AI model. If omitted, the model name will be the same as the model name in the `petal` decorator.
- `options: Dict[str, Any]`: The options for the model. The options will override the options in the `petal` decorator.
- `max_tries: int = 1`: The maximum number of tries for the parser to try to extract data. If the parser fails to extract data after `max_tries` tries, the function will raise a `ParsingFailedException` exception. If the number is negative, at most 1000 tries will be done. If the number is 0, an exception will always be raised. Note that the process will **not** be retried if the execution failed due to the AI model, e.g. the error of network connection or timeout.
- `dry_run: bool = False`: If True, the function will process without executing the AI model. The raw data passed to the parser will instead become the return value defined in the decorated (original) function. For streaming mode, the original function should return a generator.
- `api_key: str = None`: The API key for the AI model. If omitted, Rosemary will try to get the pre-set global API key (If the global API key is not set, `None` will be passed to the model API. Some APIs (such as GPT) may try to retrieve the key from your system environment variables).


A petal can be attached to either a function or a method. For a method, the first parameter should be `self` and the `self` variable will be accessible in the RML code.

If what you want is an **asynchronous** petal, just add the `async` keyword before the `def` keyword in original definition.


### set_verbose
```Python
set_verbose(verbose: bool) -> None
```
Set the verbose mode. If verbose is True, the package will print more information for debugging.

By default, verbose mode is not enabled.

### set_logger
```Python
set_logger(logger: logging.Logger) -> None
```
Set a logger for Rosemary to use. By default, Rosemary will use a logger get by `logging.getLogger('rosemary')`.

### set_logging_level
```Python
set_logging_level(level: int | str) -> None
```

Set the logging level of current logger. The value should be in the same format as in the `logging` module.

### register_generator
```Python
register_generator(model_name: str | List[str], generator: AbstractContentGenerator) -> None
```
Register a generator to the global environment. The generator will be used in the `petal` decorator by setting the `model_name` parameter.

If the `model_name` is a list of strings, the generator will be registered to all the names in the list.

### generator_list
```Python
generator_list() -> List[str]
```
Get the full list of registered generators' names. User-added generators by using `register_generator` will also be included.

### set_api_key
```Python
set_api_key(provider: str, api_key: str) -> None
```
Set the global API key for the specified provider. The provider should be the name of the AI model provider, such as `OpenAI`. Refer to [tables here](https://github.com/snw2015/Rosemary-AI?tab=readme-ov-file#model-support) for the supported providers.

### api_keys
```Python
def api_keys() -> Dict[str, str]
```
Get all the global keys in a dictionary maps from the provider name to the API key.

### set_dry_run
```Python
set_dry_run(dry_run: bool = True) -> None
```
Enable or disable the global dry run mode. If enabled, the AI model will not be executed. This will be overridden by directly passing the `dry_run` parameter to a function.
