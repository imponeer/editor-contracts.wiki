##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
# Imponeer\Contracts\Editor\Adapter\EditorAdapterInterface

Interface describing editor instance that can be rendered

## Implements:
Stringable



## Methods

| Name | Description |
|------|-------------|
|[__toString](#editoradapterinterface__tostring)||
|[getAttributes](#editoradapterinterfacegetattributes)|Gets HTML attributes for editor container|
|[getScriptCode](#editoradapterinterfacegetscriptcode)|Get script code that needs to be added to initialize editor|
|[getScriptURLs](#editoradapterinterfacegetscripturls)|Get script URL's to be included|
|[getStyleURLs](#editoradapterinterfacegetstyleurls)|Get style urls to be included|




### EditorAdapterInterface::__toString

**Description**

```php
 __toString (void)
```





**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### EditorAdapterInterface::getAttributes

**Description**

```php
public getAttributes (void)
```

Gets HTML attributes for editor container



**Parameters**

`This function has no parameters.`

**Return Values**

`array<string,string>`




<hr />


### EditorAdapterInterface::getScriptCode

**Description**

```php
public getScriptCode (void)
```

Get script code that needs to be added to initialize editor



**Parameters**

`This function has no parameters.`

**Return Values**

`string`




<hr />


### EditorAdapterInterface::getScriptURLs

**Description**

```php
public getScriptURLs (void)
```

Get script URL's to be included



**Parameters**

`This function has no parameters.`

**Return Values**

`string[]`




<hr />


### EditorAdapterInterface::getStyleURLs

**Description**

```php
public getStyleURLs (void)
```

Get style urls to be included



**Parameters**

`This function has no parameters.`

**Return Values**

`string[]`




<hr />

