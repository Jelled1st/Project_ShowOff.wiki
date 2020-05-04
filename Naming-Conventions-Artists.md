
# Artist Naming Conventions

## Directory Structure

### Art specific

_All art assets will go inside the top-level `\Assets` folder with the following structure:_

`Assets\Animations` for all animations and animation controllers, use subfolders for individual assets or asset groups

`Assets\ExampleAssets` this is the example asset folder that came with the LWRP build, don't touch this except for reference

`Assets\Materials` this is where non mesh specific or universal materials go like skyboxes, effects, generic materials etc.

`Assets\Models` this is where all meshes and their respective materials will go using subfolders for every individual asset or asset group. Every subfolder **has** to contain a `textures` folder which will contain textures and their respective materials

`Assets\Sprites` this is where non asset specific or universal textures and sprites will go like UI buttons, logos, icons etc. It's the texture equivalent to Assets\Materials

### Non Art Specific

`\Scenes` is for all scene files

`\Scripts` contains all script files

`\Settings` is for project or scene specific settings like rendering pipelines or quality setting assets

## Filetypes

### Prefixes
_These go at the start of every file._

`mesh_` for skeletal and static meshes

`tex_` for all textures, sprites and images

`mat_` for all materials

`anim_` for all animations

`animctrl_` for all animation controllers

`snd_` for all sound and audio files

`shdr_` for all (custom) shaders

### Texture Suffixes

_These are the suffixes used to identify each type of texture map and go at the end of every texture's name. These are the standard suffixes in Substance Painter's Unity 5 preset already_

`_AlbedoTransparency` Is the main color map that also includes the texture's alpha channel

`_MetallicSmoothness` The metalness and smoothness map for the material

`_Normal` The (OpenGL) normal map

### General Naming Conventions

We don't have any fixed naming conventions for your asset but generally I tend to use the following structure:

###`[test]`


## Commit Structure

 * Keep the commits atomic
	 * One commit should address one problem/change
	 * Split a larger commit into few small ones
	 * Ideally keep a commit as 1 changed file (+ 1 `*.meta` file)

 * **Important:** Include the `*.meta` file(s) corresponding to your original file(s) (if changed)
 * Do not include any changes that have nothing to do with the commit's intent


# Code conventions

## Order

```csharp
[public|protected|private|internal]
[abstract|virtual|override|sealed]
static readonly [const] Name
```

## Variables & access modifiers

### Private members

```csharp
private Type _fieldName;

[SerializedField]
private Type serializedField;
```

### Protected members

```csharp
protected Type fieldName;
```

### Public members

```csharp
public Type fieldName;
```

### Static readonly fields

```csharp
static readonly StaticReadonlyField;
```

### Methods

```csharp
MethodName()
```

### Properties

```csharp
PropertyName { get; set; }
```

### Events

```csharp
EventName
```

### Constants

```csharp
ConstantName
```

### Enums

```csharp
enum EnumName
{
	EnumValue1,
	EnumValue2
}
```

### Interfaces

```csharp
interface IName { }
```

### Types

```csharp
TypeName
```
### Namespace

```csharp
namespace NamespaceName.SubNamespace
```

### Local variables

```csharp
[var|Type] variableName;
```

### Parameters

#### Method

```csharp
methodParameter
```

#### Type

```csharp
<TTypeParameter>
```

## Brackets

```csharp
keyword
{
	// Code
}
```
