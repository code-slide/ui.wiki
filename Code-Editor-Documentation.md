Welcome to the CodeSlide.net documentation for Code Editor. This guide will help you understand how to use coding to create dynamic and engaging presentations with ease.

# 1. Setting Object Occurrences

In CodeSlide.net, you can control when and how objects appear on your slides with simple syntax. Here are the methods you can use:

## a. Single Occurrence

```markdown
<index> objectId1, [objectId2, ..., objectIdN]
```

The object(s) will appear on the specified index's occurrence of the current slide. `objectId1` is mandatory, while `objectId2` to `objectIdN` are optional.

## b. Multiple Specific Occurrences

```markdown
  <index1, [index2, ..., indexN]> objectId1, [objectId2, ..., objectIdN]
```

The object(s) will appear on the specified occurrences of the current slide.

## c. Continuous Occurrence

```markdown
<index-> objectId1, [objectId2, ..., objectIdN]
```

The object(s) will appear from the specified index's occurrence to the last occurrence of the current slide.

## d. Range of Occurrences

```markdown
<indexFrom-indexTo> objectId1, [objectId2, ..., objectIdN]
```

The object(s) will appear from the `indexFrom` occurrence to the `indexTo` occurrence (inclusive) of the current slide.

## e. Incorporation with Python

CodeSlide.net allows the integration of Python scripts to dynamically generate syntax for setting object occurrences. This feature enables users to use Python's powerful programming capabilities to control their presentations.

Here's an example of how you can use the `print()` function within a Python script to set occurrences:

```python
<Python>
print('<1-> Shape1')
num_var = 2
object_id = 'Shape2'
print(f'<{num_var}> {object_id}')
```

When compiled, the above script will produce the following output:

```markdown
<1-> Shape1
<2> Shape2
```

> **NOTE**: The `<Python>` tag must be placed once, at the end of the script (after all `<index>` tags). This tag indicates that the enclosed script should be processed as Python code.

# 2. Modifying an Occurrence's Appearance

## a. Appearance Modification syntax

You can customize the appearance of object occurrences as follows.

```markdown
<index> objectId1 = { appearanceKey1: newValue1, [appearanceKey2: newValue2, ..., appearanceKeyN: newValueN] }
```

This will override the appearance keys with new values. `appearanceKey1` is mandatory, while `appearanceKey2` to `appearanceKeyN` are optional. Furthermore, this syntax can be combined with any method for setting object occurrences. For example, the following syntax will change the appearance of appearanceKey1 to newValue1 on both objects.

```markdown
<index-> objectId1 = { appearanceKey1: newValue1 }, objectId2 = { appearanceKey1: newValue1 }
```

## b. Appearance Keys

Here is a list of appearance keys you can use to modify the properties of your objects:

| Description | Appearance Key | Value Type | Applicable Shapes | Note |
| --- | --- | --- | --- | --- |
| Fill color | `'FOREGROUND_COLOR'` | Hex string (e.g. `'#ffffff'`) | `Graphic`, `Image`, `Shape`, `Table` |  |
| Font size | `'FONT_SIZE'` | Number | `Graphic`, `Image`, `Shape`, `Line`, `Table`, `Textbox` |  |
| Image source | `'IMAGE_URL'` | URL string (e.g. `'https://www.example.com/images/dinosaur.jpg'` | `Image` |  |
| Line's left shape | `'LINE_START'` | `'None'`/`'Arrow'`/`'Triangle'` | `Line` |  |
| Line's right shape | `'LINE_END'` | `'None'`/`'Arrow'`/`'Triangle'` | `Line` |  |
| Line's type | `'LINE_TYPE'` | `'Linear'`/`'Quadratic'` | `Line` |  |
| Line's diagonal | `'LINE_CURVE'` | `'Bottom'`/`'Top'` | `Line` | 'Bottom': main diagonal, 'Top': anti-diagonal |
| Line's curve pivot | `'LINE_PIVOT'` | `'Up'`/`'Down'` | `Line` | Applied only for quadratic line |
| Reserve aspect ratio | `'ASPECT_RATIO'` | Boolean | `Image`, `Graphic` |  |
| Stroke color | `'STROKE_COLOR'` | Hex string (e.g. `'#000000'`) | `Graphic`, `Image`, `Shape`, `Line`, `Table` |  |
| Stroke thickness | `'STROKE_THICKNESS'` | Number | `Graphic`, `Image`, `Shape`, `Line`, `Table` |  |
| SVG raw code | `'SVG_CODE'` | Svg raw string (e.g. `'<svg>...</svg>'` | `Graphic` |  |
| Text alignment | `'TEXT_ALIGNMENT'` | `'left'`/`'center'`/`'right'` | `Graphic`, `Equation`, `Line`, `Shape`, `Table`, `Textbox` |  |
| Text color | `'BACKGROUND_COLOR'` | Hex string (e.g. `'#000000'`) | `Graphic`, `Equation`, `Line`, `Shape`, `Table`, `Textbox` |  |
| Text content | `'TEXT'` | String | `Graphic`, `Equation`, `Line`, `Shape`, `Table`, `Textbox` |  |