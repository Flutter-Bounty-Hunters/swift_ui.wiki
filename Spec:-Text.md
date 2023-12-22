"A view that displays one or more lines of read-only text."

https://developer.apple.com/documentation/swiftui/text/

## Typography [TODO: Jonathan]

The goal of the Flutter `Text` widget is to be a near pixel-perfect replica of SwiftUI's `Text` view. For typography that means that the font, size, text decorations, and alignments should be visually indistinguishable from what Swift UI gives. 

To familiarize yourself with typography in Apple, view the following resources:

- [Meet the expanded San Francisco font family](https://developer.apple.com/videos/play/wwdc2022/110381)
- [The details of UI typography](https://developer.apple.com/videos/play/wwdc2020/10175)
- [Typography docs](https://developer.apple.com/design/human-interface-guidelines/typography)

As you implement the API, take into account the following topics:

### Font

If no font is specified, the Text widget should use the default system font. On iOS this font is determined by the environment. Currently the default is San Francisco but this comes in different families:

- SF Pro
- SF Pro Rounded
- SF Compact
- SF Compact Rounded
- SF Mono

The family that is used is different on different device types. For example, the Pro fonts are used on iOS, iPadOS, macOS, and tvOS. However, watchOS uses the Compact fonts by default. The Flutter Text widget must display the correct font family for every device and platform when no custom font is specified by the developer.

[TODO: Demonstrate custom fonts]

### Font design

There are four choices for font design:

- `default`: SF Pro font.
- `rounded`: SF Pro Rounded font.
- `serif`: New York font.
- `monospaced`: SF mono font.

They are implemented in SwiftUI like so:

```swift
Text("default").font(.system(size: 30, design: .default))
Text("rounded").font(.system(size: 30, design: .rounded))
Text("serif").font(.system(size: 30, design: .serif))
Text("monospaced").font(.system(size: 30, design: .monospaced))
```

<img width="232" alt="font designs" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/88194dd6-60e8-485c-b6e6-577eaa16d0c1">

### Font width

Fonts have the following widths defined in order of increasing thickness. The height for all of these is the same.

- `compressed`
- `condensed`
- `standard`
- `expanded`

They are implemented in SwiftUI like so:

```swift
Text("compressed").fontWidth(.compressed)
Text("condensed").fontWidth(.condensed)
Text("standard").fontWidth(.standard)
Text("expanded").fontWidth(.expanded)
```

<img width="210" alt="Font widths" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/72b0b36f-fc1f-4043-bf8d-2e844fa4241a">


### Font weight

Fonts have the following weights defined in order of increasing thickness:

- `ultraLight`
- `thin`
- `light`
- `regular`
- `medium`
- `semibold`
- `bold`
- `heavy`
- `black`

They are implemented in SwiftUI like so:

```swift
Text("ultraLight").fontWeight(.ultraLight)
Text("thin").fontWeight(.thin)
Text("light").fontWeight(.light)
Text("regular").fontWeight(.regular)
Text("medium").fontWeight(.medium)
Text("semibold").fontWeight(.semibold)
Text("bold").fontWeight(.bold)
Text("heavy").fontWeight(.heavy)
Text("black").fontWeight(.black)
```

<img width="169" alt="font weights" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/9c9c6200-f673-4f80-810e-927cacf17ca6">

### Text size [TODO]

- font point size
- Dynamic Type
- text scale
- ScaledMetric

### Text style

The following styles are available to text:

- `bold`
- `italic`
- `monospaced`: All characters have the same width.
- `monospacedDigit`: Digits have the same width while other characters use the default font.
- `textcase`: Text is rendered as all uppercase or lowercase regardless of the case of the underlying string.
- `underlined`: Users can select the `color` and `pattern` of the underline decoration.
- `strikethrough`: Users can select the `color` and `pattern` of the strikethrough decoration.

The first few in that list are implemented in SwiftUI like so:

```swift
Text("bold").bold()
Text("italic").italic()
Text("monospaced").monospaced()
Text("monospacedDigit 123").monospacedDigit()
Text("textCase uppercase").textCase(.uppercase)
Text("textCase lowercase").textCase(.lowercase)
```

<img width="380" alt="text styles" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/dcee8f3d-8893-4ec8-a8c7-cfee09f10ef5">

Underline is implemented like this:

```swift
Text("underline").underline()
Text("red").underline(color: .red)
Text("solid").underline(pattern: .solid)
Text("dot").underline(pattern: .dot)
Text("dash").underline(pattern: .dash)
Text("dashDot").underline(pattern: .dashDot)
Text("dashDotDot").underline(pattern: .dashDotDot)
```

<img width="244" alt="underline decoration" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/51ee2c60-54f8-4efe-800f-674503057c03">

And strikethrough like this:

```swift
Text("strikethrough").strikethrough()
Text("red").strikethrough(color: .red)
Text("solid").strikethrough(pattern: .solid)
Text("dot").strikethrough(pattern: .dot)
Text("dash").strikethrough(pattern: .dash)
Text("dashDot").strikethrough(pattern: .dashDot)
Text("dashDotDot").strikethrough(pattern: .dashDotDot)
```

<img width="250" alt="strikethrough decoration" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/291c11fa-b0c9-4a33-9324-5a2e061798cc">

### Predefined text styles [TODO]

- Large title
- Title 1
- Title 2
- Title 3
- Headline
- Body
- Callout
- Subhead
- Footnote
- Caption 1
- Caption 2

### Layout [TODO]

- truncation mode
- allows tightening
- minimum scale factor
- baseline offset
- kerning
- tracking
- flips for right-to-left layout direction
- text alignment

### Multiline text [TODO]

- line limit
- line spacing
- multiline text alignment

## Localization
TODO (Matteo):

## Accessibility
TODO (Vince):

## Technical Design
TODO (Matt):