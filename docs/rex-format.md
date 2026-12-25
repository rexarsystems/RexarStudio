# The Rexar Studio project file (`.rex`)

[العربية](#بالعربية)

A `.rex` file is an editable project made with [Rexar Studio](https://github.com/rexarsystems/RexarStudio), the Windows app for animated badges, banners and avatars by Rexar Systems. It holds one design: its size, its layers, their text, pictures and motion.

Other programs also use the `.rex` extension, for example for REXX scripts. This page describes only the Rexar Studio file.

| | |
|:--|:--|
| Extension | `.rex` |
| Content | One JSON object, UTF-8 |
| Format version | `1` |
| Used since | Rexar Studio 1.0.0 (December 2026) |
| Pictures | Stored inside the file as Base64 |
| Scripts, macros, links | None. The file only holds data |
| Encryption | None |
| Largest file opened | 200 MB |
| Schema | [rex.schema.json](rex.schema.json) |

**How to recognise one:** the file is a JSON object with the keys `version`, `width`, `height`, `duration`, `fps` and `layers`.

**How to open one:** install Rexar Studio, then double-click the file. To share the finished picture, export it as GIF or another format; a `.rex` file is for editing.

## Smallest example

```json
{
  "version": 1,
  "name": "Hello",
  "width": 100,
  "height": 100,
  "duration": 2.0,
  "fps": 10,
  "background": { "color": [2, 121, 184, 255], "color2": null, "angle": 90.0 },
  "layers": [
    {
      "id": 1,
      "name": "Title",
      "kind": { "Text": { "content": "Hello", "font": "Segoe UI", "size": 28.0, "bold": true } },
      "fill": { "color": [255, 255, 255, 255], "color2": null, "angle": 90.0 },
      "stroke": 0.0,
      "stroke_color": [255, 255, 255, 255],
      "shadow": 0.0,
      "x": 50.0,
      "y": 50.0,
      "rotation": 0.0,
      "opacity": 1.0,
      "visible": true,
      "start": 0.0,
      "end": 2.0,
      "enter": "Pop",
      "enter_time": 0.6,
      "exit": "None",
      "exit_time": 0.4,
      "looping": "Shine",
      "loop_time": 2.0
    }
  ],
  "frame": null,
  "next_id": 2
}
```

## The design

Lengths are in design pixels, times in seconds, angles in degrees. The origin is the top left corner.

| Key | Meaning | Range |
|:--|:--|:--|
| `version` | Format version | `1` |
| `name` | Design name | up to 120 characters |
| `width`, `height` | Size | 16 to 4096 |
| `duration` | Length of the loop | 0.5 to 30 |
| `fps` | Frames per second | 5 to 50 |
| `background` | A fill, or `null` for transparent | |
| `layers` | Layers, from back to front | up to 200 |
| `frame` | Border around the design, or `null` | |
| `next_id` | Number for the next new layer, a whole number | 0 or more |

A **colour** is `[red, green, blue, alpha]`, each 0 to 255. A **fill** has `color`, `color2` (`null` for one colour, otherwise a gradient) and `angle` (0 is left to right, 90 is top to bottom).

## A layer

| Key | Meaning |
|:--|:--|
| `id`, `name` | Unique number, and the name shown in the app |
| `kind` | Exactly one of `Text`, `Shape`, `Image` |
| `fill` | Colour of the text or shape |
| `stroke`, `stroke_color` | Outline width and colour |
| `shadow`, `opacity` | 0 to 1 |
| `x`, `y` | Centre of the layer |
| `rotation` | Turn around the centre |
| `visible` | Shown or hidden |
| `start`, `end` | When it appears and disappears |
| `enter`, `enter_time`, `exit`, `exit_time` | How it comes in and leaves |
| `looping`, `loop_time` | Repeating motion and the length of one cycle |

| Kind | Keys |
|:--|:--|
| `Text` | `content` (up to 2000 characters), `font`, `size`, `bold`. The font is not stored in the file |
| `Shape` | `shape`, `w`, `h`, `radius`. Shapes: `Rect`, `Ellipse`, `Star`, `Burst`, `Shield`, `Heart`, `Check`, `Triangle` |
| `Image` | `data` (plain Base64 of a PNG, JPEG, WebP, GIF or BMP file, without a `data:` prefix), `w`, `h`, `radius` |

**Enter and exit:** `None`, `Fade`, `SlideUp`, `SlideDown`, `SlideLeft`, `SlideRight`, `Zoom`, `Pop`, `Spin`, `Wipe`, `Type`

**Looping:** `None`, `Pulse`, `Float`, `Swing`, `Rotate`, `Shine`, `Blink`, `Shake`

## The frame

`kind`, `color`, `color2`, `width`, `radius` (0 is sharp corners, 1 is fully round) and `time` (length of one cycle). `color2` is always a colour here, never `null`, even for kinds that use one colour.

**Kinds:** `Line`, `Double`, `Dashed`, `Corners`, `Shine`, `Fire`, `Electric`, `Neon`, `Rainbow`, `Lights`, `Stars`, `Candy`

## Compatibility and safety

- A file with a higher `version` than the app knows is refused, and the app says it was made by a newer version.
- Keys the app does not know are ignored, and are not kept when the project is saved again.
- Numbers outside their range are brought back into it when the file is opened.
- A file that is not valid JSON, or that lacks a required key, is refused.

## بالعربية

ملف `.rex` هو مشروع قابل للتعديل من برنامج [ستوديو ريكسار](https://github.com/rexarsystems/RexarStudio)، برنامج ويندوز لصنع الأوسمة والبنرات والصور الشخصية المتحركة من Rexar Systems. يضم الملف تصميمًا واحدًا: مقاسه وطبقاته ونصوصه وصوره وحركاته.

- **كيف أفتحه؟** ثبّت ستوديو ريكسار، ثم انقر الملف مرتين.
- **كيف أشارك التصميم؟** صدّره من البرنامج بصيغة GIF أو غيرها. أما ملف `.rex` فهو للتعديل.
- **ما محتواه؟** نص JSON بترميز UTF-8، والصور محفوظة داخله. لا يحتوي على أوامر برمجية ولا روابط، وليس مشفّرًا.
- **هل يفتح في الإصدارات القادمة؟** لكل ملف رقم صيغة. إذا كان الملف من صيغة أحدث من برنامجك، ينبهك البرنامج إلى ذلك، فحدّثه ثم افتح الملف.

وتستعمل برامج أخرى الامتداد نفسه، مثل نصوص لغة REXX. هذه الصفحة عن ملفات ستوديو ريكسار فقط.
