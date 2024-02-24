"A view that displays one or more lines of read-only text."

https://developer.apple.com/documentation/swiftui/text/

## Typography

The goal of the Flutter `Text` widget is to be a near pixel-perfect replica of SwiftUI's `Text` view. For typography that means that the font, size, text decorations, and alignments should be visually indistinguishable from what SwiftUI gives. 

To familiarize yourself with typography in Apple, view the following resources:

- [Meet the expanded San Francisco font family](https://developer.apple.com/videos/play/wwdc2022/110381)
- [The details of UI typography](https://developer.apple.com/videos/play/wwdc2020/10175)
- [Typography docs](https://developer.apple.com/design/human-interface-guidelines/typography)

As you implement the API, take into account the following topics.

### Default system fonts

If no font is specified, the `Text` widget should use the default system font. This font is determined by the environment. Currently the default is San Francisco but this comes in different families:

- SF Pro
- SF Pro Rounded
- SF Compact
- SF Compact Rounded
- SF Mono

The family that is used varies by device type. For example, the Pro fonts are used on iOS, iPadOS, macOS, and tvOS. However, watchOS uses the Compact fonts. The Flutter Text widget must display the correct font family for every device and platform when no custom font is specified by the developer.

**Note**: The license of the SF family fonts only allows for use on Apple devices. The swift_ui port will have to use alternative fonts on Android and other platforms.

### Custom fonts

Apple has many different system fonts that come built in besides the SF fonts. These vary depending on the platform and version. The complete list is available on the [System Fonts](https://developer.apple.com/fonts/system-fonts/) page.

To select one of these fonts, use the `Font.custom` parameter on `font`:

```swift
Text("Arial").font(.custom("Arial", size: 30))
Text("Chalkduster").font(.custom("Chalkduster", size: 30))
Text("Party LET").font(.custom("Party LET", size: 30))
Text("Snell Roundhand").font(.custom("Snell Roundhand", size: 30))
Text("Zapfino").font(.custom("Zapfino", size: 30))
```

<img width="283" alt="Screenshot 2023-12-27 at 17 13 11" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/df150573-df17-4e51-948c-62567128185c">

You can also include one of your own fonts in the app bundle. You would use it by referring to the name the same way as shown above.

### Font size

Font size is measured in points where points are a pixel density independent value. That is, a specific point size should have roughly the same physical size regardless of the device's screen pixel density.

In SwiftUI, you set the font size like so:

```swift
Text("size 6").font(.system(size: 6))
Text("size 7").font(.system(size: 7))
Text("size 8").font(.system(size: 8))
Text("size 9").font(.system(size: 9))
Text("size 10").font(.system(size: 10))
Text("size 11").font(.system(size: 11))
Text("size 12").font(.system(size: 12))
Text("size 13").font(.system(size: 13))
Text("size 14").font(.system(size: 14))
Text("size 15").font(.system(size: 15))
Text("size 16").font(.system(size: 16))
Text("size 17").font(.system(size: 17))
Text("size 18").font(.system(size: 18))
Text("size 19").font(.system(size: 19))
Text("size 20").font(.system(size: 20))
Text("size 21").font(.system(size: 21))
Text("size 22").font(.system(size: 22))
Text("size 23").font(.system(size: 23))
Text("size 24").font(.system(size: 24))
Text("size 25").font(.system(size: 25))
Text("size 26").font(.system(size: 26))
Text("size 27").font(.system(size: 27))
Text("size 28").font(.system(size: 28))
Text("size 29").font(.system(size: 29))
Text("size 30").font(.system(size: 30))
Text("size 31").font(.system(size: 31))
Text("size 32").font(.system(size: 32))
Text("size 33").font(.system(size: 33))
Text("size 34").font(.system(size: 34))
Text("size 35").font(.system(size: 35))
Text("size 36").font(.system(size: 36))
Text("size 37").font(.system(size: 37))
Text("size 38").font(.system(size: 38))
Text("size 39").font(.system(size: 39))
Text("size 40").font(.system(size: 40))
Text("size 41").font(.system(size: 41))
Text("size 42").font(.system(size: 42))
Text("size 43").font(.system(size: 43))
Text("size 44").font(.system(size: 44))
Text("size 45").font(.system(size: 45))
Text("size 46").font(.system(size: 46))
Text("size 47").font(.system(size: 47))
Text("size 48").font(.system(size: 48))
Text("size 49").font(.system(size: 49))
Text("size 50").font(.system(size: 50))
Text("size 51").font(.system(size: 51))
Text("size 52").font(.system(size: 52))
Text("size 53").font(.system(size: 53))
Text("size 54").font(.system(size: 54))
Text("size 56").font(.system(size: 56))
Text("size 58").font(.system(size: 58))
Text("size 60").font(.system(size: 60))
Text("size 62").font(.system(size: 62))
Text("size 64").font(.system(size: 64))
Text("size 66").font(.system(size: 66))
Text("size 68").font(.system(size: 68))
Text("size 70").font(.system(size: 70))
Text("size 72").font(.system(size: 72))
Text("size 76").font(.system(size: 76))
Text("size 80").font(.system(size: 80))
Text("size 84").font(.system(size: 84))
Text("size 88").font(.system(size: 88))
Text("size 92").font(.system(size: 92))
Text("size 96").font(.system(size: 96))
```

<img width="361" alt="font sizes" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/22666154-66d2-48e1-bb88-4272cf26f40f">

Here is a screenshot of a list of Flutter Text widgets and SwiftUI Text views going up to a font size of 96:

![96 compared](https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/41a95415-bc11-4c0f-9c3a-07ae72f057b2)

The SwiftUI size is a few pixels shorter than the Flutter version at "size 96". The red lines in the following image are set at the max/min of the "z" and the max/min of the "96" of the Flutter version. The image below is the SwiftUI side and shows the height difference in pixels.

<img width="1041" alt="pixel difference" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/cc7f536c-05c5-4fc2-9c6c-cd743eb72e36">

This height difference probably falls within the range of "close enough" since the pixel difference is less at smaller font sizes. We can assume that Flutter font size and SwiftUI font point size are equivalent.

However, the kerning/tracking is significantly different between the two. The following image shows SwiftUI on top and Flutter on bottom:

<img width="314" alt="width" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/c9ca8ab0-f253-42a9-aed7-e401e01ec510">

There are also very minor differences between the fonts themselves so it's unclear whether Flutter is using the default system font or not.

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

<img width="169" alt="font weights" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/9c9c6200-f673-4f80-810e-927cacf17ca6">

They are implemented in SwiftUI using `fontWeight` like so:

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

Or by selecting the `weight` parameter on the font:

```swift
Text("ultraLight").font(.system(size: 30, weight: .ultraLight))
Text("thin").font(.system(size: 30, weight: .thin))
Text("light").font(.system(size: 30, weight: .light))
Text("regular").font(.system(size: 30, weight: .regular))
Text("medium").font(.system(size: 30, weight: .medium))
Text("semibold").font(.system(size: 30, weight: .semibold))
Text("bold").font(.system(size: 30, weight: .bold))
Text("heavy").font(.system(size: 30, weight: .heavy))
Text("black").font(.system(size: 30, weight: .black))
```

### Font design

Font design is a unique category in SwiftUI. It's used as a means of choosing the default system font in the following four ways:

- `default`: SF Pro sans-serif font on iOS.
- `rounded`: SF Pro Rounded font on iOS.
- `serif`: New York font on iOS.
- `monospaced`: SF mono font on iOS.

<img width="232" alt="font designs" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/88194dd6-60e8-485c-b6e6-577eaa16d0c1">

They are implemented in SwiftUI using `fontDesign`:

```swift
Text("default").fontDesign(.default)
Text("rounded").fontDesign(.rounded)
Text("serif").fontDesign(.serif)
Text("monospaced").fontDesign(.monospaced)
```

Or, alternatively, using the `design` parameter of the font:

```swift
Text("default").font(.system(size: 30, design: .default))
Text("rounded").font(.system(size: 30, design: .rounded))
Text("serif").font(.system(size: 30, design: .serif))
Text("monospaced").font(.system(size: 30, design: .monospaced))
```

The Flutter API should use the use correct system font on Apple devices and either use a similar font on non-Apple devices or warn the developer to supply an appropriate font.

### Font width

Fonts have the following widths defined in order of increasing thickness.

- `compressed`
- `condensed`
- `standard`
- `expanded`

<img width="210" alt="Font widths" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/72b0b36f-fc1f-4043-bf8d-2e844fa4241a">

The height for all of these is the same.

They are implemented in SwiftUI like so:

```swift
Text("compressed").fontWidth(.compressed)
Text("condensed").fontWidth(.condensed)
Text("standard").fontWidth(.standard)
Text("expanded").fontWidth(.expanded)
```

The font widths appear to be a selector within a family of related system fonts, not just dynamically stretched. This is visible in the [SF font video](https://developer.apple.com/videos/play/wwdc2022/110381):

<img width="716" alt="Screenshot 2024-01-03 at 14 29 08" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/0f0f200c-be59-40bf-90ed-b12067d20bb4">

The stem thickness stays roughly the same width while the inner spacing changes. This wouldn't happen if a font was dynamically stretched during painting.

If we want a near pixel perfect replica of SwiftUI, we need access to the San Francisco fonts on native Apple devices. For non-Apple devices we can approximate things like width using some sort of dynamic stretching and/or kerning/tracking.

### Text style

The following styles are available to text:

- `bold`
- `italic`
- `monospaced`: All characters have the same width.
- `monospacedDigit`: Digits have the same width while other characters use the default font.
- `textcase`: Text is rendered as all uppercase or lowercase regardless of the case of the underlying string.

<img width="380" alt="text styles" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/dcee8f3d-8893-4ec8-a8c7-cfee09f10ef5">

These are implemented in SwiftUI like so:

```swift
Text("bold").bold()
Text("italic").italic()
Text("monospaced").monospaced()
Text("monospacedDigit 123").monospacedDigit()
Text("textCase uppercase").textCase(.uppercase)
Text("textCase lowercase").textCase(.lowercase)
```

### Text decoration

There are two different decorations that you can add to text:

- `underlined`: Users can select the `color` and `pattern` of the underline decoration.
- `strikethrough`: Users can select the `color` and `pattern` of the strikethrough decoration.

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

**Note**: Shadow is not currently implemented in SwiftUI, but will likely be implemented in the future. We could proactively implement it in Flutter.

### Foreground style

You can set the text foreground style using `foregroundStyle`, which takes a `ShapeStyle`. [ShapeStyle](https://developer.apple.com/documentation/swiftui/shapestyle) is a protocol used to define how some shape is painted. It is a color or a pattern. It's a style for painting any shape and that includes text and text backgrounds. Implementations of `ShapeStyle` include:

- Single color
- Gradient colors
- Hierarchy styles (primary, secondary, etc.)
- Selection style
- Background style
- Foreground style (perhaps similar to onPrimary color theme in Flutter)
- Tint
- Material (a translucent layer applied over something)
- Image paint (a repeated image painted over a shape)

[This article](https://swiftwithmajid.com/2021/11/17/the-many-faces-of-shapestyle-in-swiftui/) goes into more details about ShapeStyle and [this article](https://swiftwithmajid.com/2021/10/28/blur-effect-and-materials-in-swiftui/) goes into more detail about Materials.

As a color, `ShapeStyle` is applied like so:

<img width="152" alt="foreground colors" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/94b8d8e0-f566-49ea-a082-38d20f3ffdfe">

```swift
Text("black").foregroundStyle(.black)
Text("blue").foregroundStyle(.blue)
Text("brown").foregroundStyle(.brown)
Text("cyan").foregroundStyle(.cyan)
Text("gray").foregroundStyle(.gray)
Text("green").foregroundStyle(.green)
Text("indigo").foregroundStyle(.indigo)
Text("mint").foregroundStyle(.mint)
Text("orange").foregroundStyle(.orange)
Text("pink").foregroundStyle(.pink)
Text("purple").foregroundStyle(.purple)
Text("red").foregroundStyle(.red)
Text("teal").foregroundStyle(.teal)
Text("white").foregroundStyle(.white)
Text("clear").foregroundStyle(.clear)
```

Or a gradient, like this:

<img width="279" alt="foreground gradients" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/1e52ddf4-d44f-441f-985c-6f5f090c27ce">

```swift
Text("linearGradient")
    .foregroundStyle(.linearGradient(
        colors: [.red, .blue, .green, .yellow],
        startPoint: .leading,
        endPoint: .trailing
    ))
Text("AngularGradient")
    .foregroundStyle(AngularGradient(
        colors: [.red, .blue, .green, .yellow],
        center: .center
    ))
Text("conicGradient")
    .foregroundStyle(.conicGradient(
        colors: [.red, .blue, .green, .yellow],
        center: .center
    ))
Text("ellipticalGradient")
    .foregroundStyle(.ellipticalGradient(
        colors: [.red, .blue, .green, .yellow]
    ))
Text("RadialGradient")
    .foregroundStyle(RadialGradient(
        colors: [.red, .blue, .green, .yellow],
        center: .center,
        startRadius: 30,
        endRadius: 100
    ))
```

Or as a material, like the following:

<img width="289" alt="Screenshot 2023-12-28 at 18 34 09" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/3abea305-4b9d-4d3e-9496-424d401dc2a2">

```swift
VStack(alignment: .leading) {
    Text("ultraThinMaterial").foregroundStyle(.ultraThinMaterial)
    Text("thinMaterial").foregroundStyle(.thinMaterial)
    Text("regularMaterial").foregroundStyle(.regularMaterial)
    Text("thickMaterial").foregroundStyle(.thickMaterial)
    Text("ultraThickMaterial").foregroundStyle(.ultraThickMaterial)
}.background(.blue)
```

### Background

The `background` modifier also takes a `ShapeStyle`:

<img width="331" alt="background" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/9cc5ccfc-00ee-49ac-adeb-8a03eb5a8285">

```swift
Text("background color").background(.yellow)
Text("background gradient").background(.linearGradient(
    colors: [.red, .blue],
    startPoint: .leading,
    endPoint: .trailing
))
```

Background painting is a plain rectangle the size of the entire Text view, including with multi-line text. However, placing `padding` before or after the `background` affects the size of the background.

<img width="333" alt="background" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/a47c2cc5-675c-447c-9ea8-6f44c11a774a">

```swift
Text("background color\nhello")
    .padding()
    .background(.yellow)

Text("background gradient\nhello").background(.linearGradient(
    colors: [.red, .blue],
    startPoint: .leading,
    endPoint: .trailing
))

Text("background color\nhello")
    .background(.yellow)
    .padding()

Text(attributedString)
   .background(.green)
```

### Predefined text styles

SwiftUI predefines a list of text styles for various purposes within an app:

- `largeTitle`
- `title`
- `title2`
- `title3`
- `headline`
- `body`
- `callout`
- `subheadline`
- `footnote`
- `caption1`
- `caption2`

<img width="193" alt="predefined text styles" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/59aab5e0-5aa3-4ef2-a713-bc294f0fc6be">

They can be applied to a Text view like so:

```swift
Text("largeTitle").font(.largeTitle)
Text("title").font(.title)
Text("title2").font(.title2)
Text("title3").font(.title3)
Text("headline").font(.headline)
Text("body").font(.body)
Text("callout").font(.callout)
Text("subheadline").font(.subheadline)
Text("footnote").font(.footnote)
Text("caption").font(.caption)
Text("caption2").font(.caption2)
```

Each of those styles are built from specific values for the following three components:

- Weight
- Size (points)
- Leading (points) (pronounced /'lɛdɪŋ/ and meaning line spacing, like the lead metal that used to be used in typesetting)

The values for weight, size, and leading vary depending on the following contexts:

- Dynamic Type (xSmall, Small, Medium, Large, xLarge, xxLarge, xxxLarge)
- Accessibility (AX) level (AX1, AX2, AX3, AX4, AX5)
- Platform (iOS, ipadOS, macOS, tvOS, watchOS)

The specific numerical values are provided in the [SwiftUI typography specs](https://developer.apple.com/design/human-interface-guidelines/typography#Specifications). Flutter needs to match all of these. Dynamic type and accessibility are basically the same. Together they form a 12-part scale (see the next section). The question is, do we have access to the iOS dynamic type from Flutter? We do have access to the platform. After that it should just be a matter of mapping the published [SwiftUI typography specs](https://developer.apple.com/design/human-interface-guidelines/typography#iOS-iPadOS-Dynamic-Type-sizes) to some sort of table within swift_ui.

### Dynamic Type

Dynamic Type refers to text that is scaled according to the device's system settings. Users should be able to choose a desired font size and have that size reflected in every app on their device. Dynamic type is not available on macOS, but in iOS it is available by going to Settings > Display & Brightness > Text Size. This gives you access to seven sizes, which in the [documentation](https://developer.apple.com/design/human-interface-guidelines/typography#iOS-iPadOS-Dynamic-Type-sizes) are known as:

- xSmall
- Small
- Medium
- Large
- xLarge
- xxLarge
- xxxLarge

You can gain access to five additional sizes by going to Settings > Accessibility > Display & Text Size > Larger Text > Larger Accessibility Sizes. These sizes are referred to in the [documentation](https://developer.apple.com/design/human-interface-guidelines/typography#iOS-iPadOS-larger-accessibility-type-sizes) as:

- AX1
- AX2
- AX3
- AX4
- AX5

Dynamic Type affects all of the predefined text styles, but as an example, here is the font point size for the `body` style on iOS and ipadOS:

- xSmall: 14
- Small: 15
- Medium: 16
- Large: 17
- xLarge: 19
- xxLarge: 21
- xxxLarge: 23
- AX1: 28
- AX2: 33
- AX3: 40
- AX4: 47
- AX5: 53

Here are images of how the twelve Dynamic Type settings affect each of the predefined text styles:

<img width="176" alt="xSmall" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/082c1ca4-a92f-440b-aeea-3efee7e58857">
<img width="179" alt="Small" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/cfdc54cb-469f-4e7d-9967-d3929b2d97dc">
<img width="181" alt="Medium" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/c4959f23-ca9d-4875-aadb-df6c514e7a7a">
<img width="183" alt="Large" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/85853f28-71ae-4c76-b21e-15f26da4c3fe">
<img width="190" alt="xLarge" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/a221c6c9-bb28-4442-b33a-d0dc197925bf">
<img width="201" alt="xxLarge" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/749a74fb-bab0-4d67-8822-a70950394594">
<img width="207" alt="xxxLarge" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/c72baac2-66d5-47e0-b23f-144a48244a49">
<img width="222" alt="AX1" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/352d9f05-a589-4f3d-a7fa-25a70bf99b26">
<img width="237" alt="AX2" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/ae5f1e6c-f23e-4018-9702-efb36bf466dd">
<img width="252" alt="AX3" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/3b49b14f-bb92-47b2-859d-7163c8b764c4">
<img width="275" alt="AX4" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/e9a56247-704e-4b31-994f-2457abc00bb5">
<img width="309" alt="AX5" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/e1570a17-f7b0-4ae2-8faf-243f6277abae">

All of those used the same code:

```swift
Text("largeTitle").font(.largeTitle)
Text("title").font(.title)
Text("title2").font(.title2)
Text("title3").font(.title3)
Text("headline").font(.headline)
Text("body").font(.body)
Text("callout").font(.callout)
Text("subheadline").font(.subheadline)
Text("footnote").font(.footnote)
Text("caption").font(.caption)
Text("caption2").font(.caption2)
```

Only the Dynamic Type setting was adjusted.

**Note**: Rather than running the simulator and changing the system settings to see the effect of each of these, you can view them easily in the Xcode Preview window by clicking the Device Settings button:

<img width="500" alt="Device Settings: Dynamic Type" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/200b5d00-5c7b-463d-85a3-6f91bc46ca28">

Dynamic Type is applied to the system font only if you specify one of the predefined text styles. 

```swift
// Dynamic Type not applied
Text("body")

// Dynamic Type applied
Text("body").font(.body)

// Dynamic Type not applied
Text("body").font(.system(size: 10))
```

<img width="206" alt="Dynamic Type with system font" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/56ab34c2-0f69-4508-8636-8ed2ef2067d7">

With a custom font, Dynamic Type is applied if you use the `size` parameter but not applied if you use the `fixedSize` parameter.

```swift
// Dynamic Type applied
Text("body").font(.custom("arial", size: 30))

// Dynamic Type overridden
Text("body").font(.custom("arial", fixedSize: 30))
```

<img width="206" alt="Dynamic Type with custom font" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/07b3e391-ff97-4ad3-a00b-0e0aa18241a0">

When applied, the scaling is done in relation to the `body` size by default, but you can select another style to scale with by using the `relativeTo` parameter. 

```swift
// Dynamic Type applied (relative to body)
Text("body").font(.custom("arial", size: 30, relativeTo: .body))

// Dynamic Type applied (relative to largeTitle)
Text("body").font(.custom("arial", size: 30, relativeTo: .largeTitle))
```

<img width="206" alt="Dynamic Type relative to style" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/717dfa92-7398-4c53-a16a-5373edd96729">

You can also adjust other values (such as padding) in response to the user's current Dynamic Type setting. To achieve this, use the `@ScaledMetric` property wrapper:

```swift
struct MyView: View {
    @ScaledMetric var scale = 100.0

    var body: some View {
        Text("ScaledMetric: \(scale)")
            .padding(.leading, scale / 10)
```

**Note**: `leading` here is pronounced /'lidɪŋ/, not /'lɛdɪŋ/. It refers to the padding at beginning (left side) of the view and is in contrast to `trailing` (ending or right side).

Here are the values of how `100.0` is scaled for each of the Dynamic Type settings:

- xSmall: 86.33
- Small: 91.0
- Medium: 95.33
- Large: 100.0
- xLarge: 109.0
- xxLarge: 118.33
- xxxLarge: 131.67
- AX1: 154.67
- AX2: 181.67
- AX3: 218.33
- AX4: 254.67
- AX5: 281.67

The scale depends on the initial value and is not precisely the same scale for other initial values. For example, if the initial value is 1.0, the scale will never go below 1.0, even for xSmall. 

**TODO**: If the `ScaledMetric` value is not available from the system, more work needs to be done to discover the scaling algorithm.

### Truncation mode

Truncation mode affects where ellipses are added to a string to indicate truncated text when the entire string doesn't fit in the allotted space. There are three options for `truncationMode`:

- `tail`: Cut off the end of the string and add the ellipses there.
- `middle`: Cut out the middle of the string and add the ellipses there.
- `head`: Cut off the beginning of the string and add the ellipses there.

<img width="214" alt="truncation mode LTR" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/3dc16c44-99a0-40ab-98d7-be18b1d8a5d4">

```swift
Text("Brevity is the soul of wit.")
    .frame(width: 150)
    .border(.black)
    .lineLimit(1)
    .truncationMode(.tail)

Text("Brevity is the soul of wit.")
    .frame(width: 150)
    .border(.black)
    .lineLimit(1)
    .truncationMode(.middle)

Text("Brevity is the soul of wit.")
    .frame(width: 150)
    .border(.black)
    .lineLimit(1)
    .truncationMode(.head)
```

Be aware that `head` is on the right and `tail` on the left for right-to-left (RTL) languages like Arabic or Hebrew.

<img width="213" alt="truncation mode RTL" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/b8339b42-660a-4f86-9a3f-dcff3656c2cb">

```swift
Text("هذا سطر طويل من النص")
    .frame(width: 150)
    .border(.black)
    .lineLimit(1)
    .truncationMode(.tail)

Text("هذا سطر طويل من النص")
    .frame(width: 150)
    .border(.black)
    .lineLimit(1)
    .truncationMode(.middle)

Text("هذا سطر طويل من النص")
    .frame(width: 150)
    .border(.black)
    .lineLimit(1)
    .truncationMode(.head)
```

**Note**: That was a Google translate of "This is a long line of text." into Arabic, so it might not be grammatically correct.

### Allow tightening

You can squeeze in a little more text if you set the `allowsTightening` flag to `true`. This will reduce the space around characters in a string by just a little. See also the sections below on kerning and tracking. In the following image, the first line allows tightening while the second doesn't:

<img width="214" alt="tightening" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/6f06381b-a7b8-49ee-8850-5ecd1993e44a">

```swift
Text("Brevity is the soul of wit.")
    .frame(width: 150)
    .border(.black)
    .lineLimit(1)
    .allowsTightening(true)

Text("Brevity is the soul of wit.")
    .frame(width: 150)
    .border(.black)
    .lineLimit(1)
    .allowsTightening(false)
```

### Text scale

`Text.scale` does not allow you to set an arbitrary scale but rather two logical scales:

- `default`
- `secondary`

<img width="164" alt="Text.scale" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/30d663e4-6950-4c51-a575-57da0310cd8e">

They can be applied like so:

```swift
Text("default").textScale(.default)
Text("secondary").textScale(.secondary)
```

### Minimum scale factor

Another option to make text fit in a small space is to scale it down. For this you can set the `minimumScaleFactor` to a value between 0.0 and 1.0. The default is 1.0. SwiftUI then attempts to make the entire string fit by scaling down the size. But only up to a point. If the string still doesn't fit, it will be truncated.

<img width="212" alt="minimumScaleFactor" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/a257ffdc-4bb6-4c90-b429-234e14a6bb9d">

```swift
Text("Brevity is the soul of wit.")
    .frame(width: 150)
    .border(.black)
    .lineLimit(1)
    .minimumScaleFactor(1.0)

Text("Brevity is the soul of wit.")
    .frame(width: 150)
    .border(.black)
    .lineLimit(1)
    .minimumScaleFactor(0.7)

Text("Brevity is the soul of wit.")
    .frame(width: 150)
    .border(.black)
    .lineLimit(1)
    .minimumScaleFactor(0.5)

Text("Brevity is the soul of wit.")
    .frame(width: 150)
    .border(.black)
    .lineLimit(1)
    .minimumScaleFactor(0.3)

Text("Brevity is the soul of wit.")
    .frame(width: 150)
    .border(.black)
    .lineLimit(1)
    .minimumScaleFactor(0.1)
```

### Baseline offset

The baseline is the line on which text normally sits, though some letters may go below the baseline. In the image below, you can see the "y" goes below the baseline:

<img width="375" alt="baseline" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/bc356c03-7757-4860-b6dc-d34e80dced4a">

In SwiftUI you can move text above or below the baseline using `baselineOffset`:

```swift
HStack() {
    Text("lower").baselineOffset(-10)
    Text("normal")
    Text("higher").baselineOffset(10)
}
```

<img width="323" alt="baselineOffset" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/4626074d-0f07-4f00-92f2-cf46e2db6f1f">

### Kerning and tracking

Kerning refers to the spacing between glyphs. (A glyph is a particular rendering of a character or combination of characters in a font.) Some glyphs look better when closer together and some look better when further apart. Because of this, glyph spacing is built into the font itself. You can see this in the example below. The "V" and "A" partially overlap vertically when placed next to each other. 

<img width="102" alt="VA kerning" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/864dcb80-2125-48d1-9930-4bf3123d0e42">

Even though the font normally handles kerning, you can also adjust the character offsets in SwiftUI by setting the `kerning` modifier like so:

```swift
Text("kerning").kerning(-3)
Text("kerning").kerning(-2)
Text("kerning").kerning(-1)
Text("kerning").kerning(0)
Text("kerning").kerning(1)
Text("kerning").kerning(2)
Text("kerning").kerning(3)
```

Here is the result:

<img width="174" alt="kerning" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/700fd8b7-6369-4143-89fe-6724ff0f691e">

You can accomplish something similar with the `tracking` modifier. Tracking adds or removes white space after every character. Take the example from above but replace `kerning` with `tracking`:

```swift
Text("tracking").tracking(-3)
Text("tracking").tracking(-2)
Text("tracking").tracking(-1)
Text("tracking").tracking(0)
Text("tracking").tracking(1)
Text("tracking").tracking(2)
Text("tracking").tracking(3)
```

<img width="188" alt="tracking" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/a36f4099-a14c-4ae3-9d92-8ce9ebdd72be">

With the text and font used in the examples above, there is no difference between kerning and tracking. Where kerning makes a difference is when the font contains ligatures. Ligatures are special glyphs used to display a combination of characters. For example, some fonts have a ligature for "fl" and "fi". Apparently the San Francisco fonts do not, but it is visible in the system Zapfino font.

The following SuiftUI code demonstrates this:

```swift
Text("flight")
    .font(.custom("Zapfino", size: 20))

Text("flight")
    .font(.custom("Zapfino", size: 20))
    .kerning(20)

Text("flight")
    .font(.custom("Zapfino", size: 20))
    .tracking(20)
```

The first example is the word "flight" without kerning or tracking. The second example uses kerning to separate the characters while still maintaining the "fl" ligature. The third example uses tracking to add space after every character and ignores the ligature.

<img width="257" alt="ligature maintained by kerening" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/3229be4b-5e13-4252-81df-0f5e7b314b10">

So, use kerning when you care about maintaining ligatures. Otherwise, use tracking.

Note that SwiftUI uses preset tracking values for every font point size of the default fonts for [iOS, iPadOS, and visionOS](https://developer.apple.com/design/human-interface-guidelines/typography#iOS-iPadOS-visionOS-tracking-values), [macOS](https://developer.apple.com/design/human-interface-guidelines/typography#macOS-tracking-values), and [tvOS](https://developer.apple.com/design/human-interface-guidelines/typography#tvOS-tracking-values). Flutter needs to match these.

### Attributed strings

Many of the styles above can be combined into a single string using character ranges for each attribute. This is accomplished in Swift UI using [`AttributedString`](https://developer.apple.com/documentation/foundation/attributedstring). 

<img width="761" alt="attributed string" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/7d5fd4d8-ca36-4633-82d1-c9d58418c5c9">

To accomplish that, you first define the string with its attributed style ranges like so:

```swift
var attributedString: AttributedString {
    var attributedString = AttributedString("backgroundColor, foregroundColor, baselineOffset, font, kern, tracking, strikethroughStyle, underlineStyle")
    
    var range = attributedString.range(of: "backgroundColor")!
    attributedString[range].backgroundColor = .yellow
    
    range = attributedString.range(of: "foregroundColor")!
    attributedString[range].foregroundColor = .blue
    
    range = attributedString.range(of: "baselineOffset")!
    attributedString[range].baselineOffset = 10
    
    range = attributedString.range(of: "font")!
    attributedString[range].font = UIFont(name: "Chalkduster", size: 18.0)
    
    range = attributedString.range(of: "kern")!
    attributedString[range].kern = 10
    
    range = attributedString.range(of: "tracking")!
    attributedString[range].tracking = -2
    
    range = attributedString.range(of: "strikethroughStyle")!
    attributedString[range].strikethroughStyle = .single
    
    range = attributedString.range(of: "underlineStyle")!
    attributedString[range].underlineStyle = .single

    return attributedString
}
```

Then you give the attributed string directly to the `Text` view:

```swift
Text(attributedString)
```

Using the same method, you can also overlap different styles:

<img width="387" alt="overlapping styles" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/362d1522-c16d-42de-8753-cf16abec8b60">

```swift
var overlappingStyles: AttributedString {
    var attributedString = AttributedString("SwiftUI Attributed Strings")
    
    var range = attributedString.range(of: "ftUI Attributed Str")!
    attributedString[range].backgroundColor = .yellow
    
    range = attributedString.range(of: "Strings")!
    attributedString[range].foregroundColor = .red
    
    range = attributedString.range(of: "SwiftUI")!
    attributedString[range].font = UIFont(name: "Chalkduster", size: 24)

    return attributedString
}
```

Even Markdown is supported:

<img width="574" alt="markdown" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/a3c2c9df-2226-481b-84fc-c5c680ccab41">

```swift
var markdown: AttributedString {
    do {
        let attributedString = try AttributedString(markdown: "**Markdown!** Please visit our [website](https://example.com)")
        return attributedString
    } catch {
        print("Error parsing markdown: \(error)")
        return AttributedString("Error")
    }
}
```

### Multiline text alignment

Multiline text can have the following alignments in SwiftUI:

- `leading`: The text is left aligned.
- `center`: The text is centered on every line.
- `trailing`: The text is right aligned.

<img width="214" alt="Multiline text alignment" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/8deba9cc-31b6-40f2-a954-f2924cae1792">

```swift
Text("To be, or not to be, that is the question:")
    .frame(width: 120)
    .border(.black)
    .multilineTextAlignment(.leading)

Text("To be, or not to be, that is the question:")
    .frame(width: 120)
    .border(.black)
    .multilineTextAlignment(.center)

Text("To be, or not to be, that is the question:")
    .frame(width: 120)
    .border(.black)
    .multilineTextAlignment(.trailing)
```

One would expect that in RTL contexts, `leading` and `trailing` would have the opposite alignments, but that is apparently not the case:

<img width="213" alt="RTL multiline text alignment" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/ea6d4a51-4113-4193-8df3-a1afc1cf1d8a">

```swift
Text("هذا سطر طويل من النص")
    .frame(width: 150)
    .border(.black)
    .multilineTextAlignment(.leading)

Text("هذا سطر طويل من النص")
    .frame(width: 150)
    .border(.black)
    .multilineTextAlignment(.center)

Text("هذا سطر طويل من النص")
    .frame(width: 150)
    .border(.black)
    .multilineTextAlignment(.trailing)
```

Currently justified text is not supported in SwiftUI. We could proactively support it in Flutter.

### Line limit

You can limit the number of lines that are shown in multiline text by using `lineLimit`. A default of `nil` will show all of the lines.

The following image shows one, two, and all lines:

<img width="210" alt="line limit" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/8d309e5a-6494-4f58-aa9b-14ef09b3a794">

```swift
Text("To be, or not to be, that is the question.")
    .frame(width: 150)
    .border(.black)
    .lineLimit(1)

Text("To be, or not to be, that is the question.")
    .frame(width: 150)
    .border(.black)
    .lineLimit(2)

Text("To be, or not to be, that is the question.")
    .frame(width: 150)
    .border(.black)
    .lineLimit(nil)
```

### Line spacing

You can use `lineSpacing` to increase the amount of space between lines. 

In the first example below, there is no additional spacing. The second example adds 10 points of additional spacing.

<img width="261" alt="lineSpacing" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/10300220/7fda035c-8311-41b5-935c-6d2f69568ee4">

```swift
Text("To be, or not to be, that is the question.")
    .frame(width: 150)
    .border(.black)
    .lineSpacing(0.0)

Text("To be, or not to be, that is the question.")
    .frame(width: 150)
    .border(.black)
    .lineSpacing(10.0)
```

## Localization

SwiftUI is not the only UI framework developed by Apple to build natively on Apple platforms. UIKit and AppKit are older frameworks, but still widely used. They can even be integrated inside SwiftUI. Some localization constructs are shared between these frameworks and since SwftUI is the youngest of the family, there are some limitations or awkward edge cases when using some of them. They will be noted where relevant.

[Supporting multiple languages in your app](https://developer.apple.com/documentation/xcode/supporting-multiple-languages-in-your-app) is a good overview of the tools available for localization. Look at [Xcode's localization documentation](https://developer.apple.com/documentation/xcode/localization) for more information and examples.

### Localizable initializers

#### String literal

If you initialize a text view with a string literal, the view uses the [`init(_:tableName:bundle:comment:)`](https://developer.apple.com/documentation/swiftui/text/init(_:tablename:bundle:comment:)) initializer, which interprets the string as a localization key and looks up its localization value for the app's locale in the given table. If the locale is not supported, the table is not found or there is no value for the key, its value is displayed in the UI as is.

```swift
Text("pencil") // displays "pencil" if no localization is found
```

#### Variable

If you intialize a text view with a variable value, the view uses the [`init(_:)`](https://developer.apple.com/documentation/swiftui/text/init(_:)-9d1g4) initializer, which doesn’t localize the string. However, you can request localization by creating a [`LocalizedStringKey`](https://developer.apple.com/documentation/swiftui/localizedstringkey) instance first, which triggers the [`init(_:tableName:bundle:comment:)`](https://developer.apple.com/documentation/swiftui/text/init(_:tablename:bundle:comment:)) initializer instead:

```swift
let writingImplement = "pencil"

Text(writingImplement) // displays "pencil" for all locales

Text(LocalizedStringKey(writingImplement)) // uses localization
```

#### Verbatim

To explicitly bypass localization for a string literal, use the [`init(verbatim:)`](https://developer.apple.com/documentation/swiftui/text/init(verbatim:)) initializer.

```swift
Text(verbatim: "pencil") // displays "pencil" for all locales
```

#### LocalizedStringResource

[`LocalizedStringResource`](https://developer.apple.com/documentation/foundation/localizedstringresource) can be used to specify the Text initializer parameters outside of UI code, for example:

```swift
struct SomeController {
	static var title = LocalizedStringResource(
		"pencil",
		table: "MyTable",
		comment: "my comment",
	)
}

// these display the same thing
Text(SomeController.title)
Text("pencil", table: "MyTable", comment: "my comment")
```

**Note:** One of the uses for a `LocalizedStringResource` is "to provide localizable strings with lookups you defer to a later time". In Swift this refers to the passing of localizable strings to other processes, which may have different locales from the process where they originated from. It's unclear if this capability can be useful in the context of the swift_ui package.

#### String

[`String`](https://developer.apple.com/documentation/swift/string/), in the context of localization, has initializers of the form `init(localized:...)` that take similar parameters to the [String literal](#string-literal) initializer. For example:  [`init(localized:defaultValue:options:table:bundle:locale:comment:)`](https://developer.apple.com/documentation/swift/string/init(localized:defaultvalue:options:table:bundle:locale:comment:)).

The new parameters are:
- `defaultValue`: can be used to specify the localized value for the default locale. Useful when the value of `localized` isn't intended to be displayed.
- `options`: used to specify formatting options.
- `locale`: can be used to explicitly specify a locale.

```swift
Text(LocalizedStringKey(String(localized: "pencil")))
```

**Note:** we need to use `LocalizedStringKey` because `String` is not a string literal (see [variable section](#variable)).

#### AttributedString

[`AttributedString`](https://developer.apple.com/documentation/foundation/attributedstring) can be used to associate style and attributes to runs of text. Like [`String`](#string), it has various initializers of the type [`init(localized:options:table:bundle:locale:comment:)`](https://developer.apple.com/documentation/foundation/attributedstring/3867590-init), with the parameters playing the same roles.

```swift
let attributed = AttributedString(localized: "pencil")
Text(attributed)
```

**Note**: With `AttributedString` the localized value can only be displayed in the language currently set in the system and cannot be specified as a specific language, even setting the `locale` attribute does not work. This is one of the incompatibilities I was referring to before.

#### Remarks

`String` and `AttributedString` are awkward to work with in swiftUI (localization-wise, at least), and don't seem to be completely supported. A more through investigation is needed to discover their limits in swiftUI, but this goes outside of the `Text` specification. Besides, all the features offered by them can be achieved with the `Text` view and string literals directly, albeit with a different API.

This needs to be investigated further.

### String catalogs

In the initializers mentioned untile now there is the *table* parameter. This refers to the name of the file that contains the localization values for the Text's string. There are various file formats available to create these tables: `Strings` and `Stringsdict` files (legacy), and `String catalog`s.
The latter are the recommended format for new projects in Xcode 15 ([example here](https://developer.apple.com/documentation/xcode/localizing-and-varying-text-with-a-string-catalog)). They can be auto-generated for swiftUI code from Xcode using the build setting `SWIFT_EMIT_LOC_STRINGS = YES`.

A String catalog is a json file with the `.xcstrings` extension, and the usually only one is needed (named `Localizable`). If more are needed (for a better organization or to split a large one) the convention is to name them `LocalizableXXX` (eg. LocalizableFoo, LocalizableBar), but any name is acceptable. For example, you could have one catalog per feature: `LocalizableSettings`, `LocalizableAuthentication`, `LocalizableHome` ecc. The same file contains the localization for its keys in all the supported locales.
Xcode renders them with an interactive UI:

<img width="1496" alt="Screenshot 2024-01-12 at 23 59 57" src="https://github.com/Flutter-Bounty-Hunters/swift_ui/assets/54111322/63ac6418-c152-4c51-9ef4-f6d77a2e7957">

Another parameter of the initializers is `bundle`. It is used to lookup localizations in a bundle that is external the application. This functionality is not useful for the `swift_ui` package. 

### Automatic grammar agreement

For some supported languages, swiftUI can automatically choose the correct gender, plural form or pronoun for a sentence, without the need to specify anything in the string catalogs.
In the example, note that the displayed string has been adapted ("grandi" instead of "grande", "insalate" instead of "insalata"), just by adding the `inflect: true` attribute.

```swift
let quantity = 2
let size = LocalizedStringResource("large") // grande in italian
let food = LocalizedStringResource("salad") // insalata in italian

Text("Add ^[\(quantity) \(size) \(food)](inflect: true) to your order")
// Displays "Aggiungi 2 grandi insalate al tuo ordine" in italian
```

See the [WWDC video](https://developer.apple.com/videos/play/wwdc2023/10153/) for more info.

**Note:** There are other mechanisms like this ([Term of address](https://developer.apple.com/documentation/foundation/termofaddress), [Inflection rule](https://developer.apple.com/documentation/foundation/inflectionrule), [Morphology](https://developer.apple.com/documentation/foundation/morphology), [Inflection concept](https://developer.apple.com/documentation/foundation/inflectionconcept)), that affect all localizable strings, even outside the `Text` view, that need their own specification. It's unclear how we can achieve something similar in the `swift_ui` package.

## Accessibility

Swift's [`Text`](https://developer.apple.com/documentation/swiftui/text) contents are read out loud by default by VoiceOver. The `Text` offers various methods for [configuring VoiceOver](https://developer.apple.com/documentation/swiftui/text#configuring-voiceover) and [providing accessibility information](https://developer.apple.com/documentation/swiftui/text#providing-accessibility-information).

### VoiceOver Basics

If you are unfamiliar with VoiceOver, here is a very brief guide on VoiceOver Basics to make sure you know how to test our example application.

It's [recommended](https://forums.developer.apple.com/forums/thread/83458) to use a real physical device for accessibility testing, but as a fallback option, the [Accessibility Inspector](https://developer.apple.com/documentation/accessibility/accessibility-inspector#//apple_ref/doc/uid/TP40012619-CH3-SW1) is also available (this won't be discussed in this spec).

#### Turn on VoiceOver

To [turn on VoiceOver](https://support.apple.com/guide/iphone/turn-on-and-practice-voiceover-iph3e2e415f/ios), go to *Settings > Accessibility > VoiceOver*, then toggle the switch for the VoiceOver. Now, your phone is in "VoiceOver mode" and the screen's content will be read out loud.

VoiceOver changes the gestures you use to control your phone, the gestures you are familiar with will no longer work! When VoiceOver is on, you need to use VoiceOver gestures to operate iPhone, so to prevent any headache (e.g. not being able to turn off VoiceOver after your accessibility testing is complete), make sure you familiarize yourself with VoiceOver gestures in the next section before you toggle VoiceOver.

#### VoiceOver gestures

Here, I share the VoiceOver gestures that you'll probably need to use to test our example app's accessibility.

* jump to next and previous items: **swipe right and left**
* select and speak item: **single tap**
* activate item, e.g. "click" on a button to jump to the next screen, or open an application: **double tap**
* access rotor: **rotate two fingers** (as if you’re turning a dial)
  * the rotor will show up, and you can switch between the rotor's options by rotating clockwise or counterclockwise. If you are happy with the selection (e.g. headings for testing the `accessibilityHeading` below), lift up your fingers.
* jump to next or previous item depending on the rotor settings (e.g. jump to next heading): **swipe up and down**
* scroll up or down one page: **three finger swipe up or down**
* go to home: **drag one finger up from the bottom edge of the screen until you hear two rising tones**
* open app switcher: **drag one finger up from the bottom edge of the screen until you hear three rising tones**

Please reference the  [official guide on VoiceOver gestures](https://support.apple.com/guide/iphone/use-voiceover-gestures-iph3e2e2281/17.0/ios/17.0) and the [guide on how to operate your phone](https://support.apple.com/guide/iphone/operate-iphone-when-voiceover-is-on-iph3e2e2329/ios) (unlock, go to home, switch apps) in case you get stuck.

### `speechAdjustedPitch`

The pitch of the spoken text can be raised and lowered with the [`speechAdjustedPitch`](https://developer.apple.com/documentation/swiftui/text/speechadjustedpitch(_:)) instance method. The instance method receives a `Double` value indicating how much higher or lower to change the pitch.

> Values between `-1` and `0` result in a lower pitch while values between `0` and `1` result in a higher pitch. The method clamps values to the range `-1` to `1`.

```swift
Text("Lowered pitch").speechAdjustedPitch(-1.0)
Text("Slightly lowered pitch").speechAdjustedPitch(-0.3)
Text("Normal pitch").speechAdjustedPitch(0)
Text("Slightly raised pitch").speechAdjustedPitch(0.3)
Text("Raised pitch").speechAdjustedPitch(1.0)
```

### `speechAlwaysIncludesPunctuation`

The [`speechAlwaysIncludesPunctuation`](https://developer.apple.com/documentation/swiftui/text/speechalwaysincludespunctuation(_:)) *"sets whether VoiceOver should always speak all punctuation in the text view"*.

When enabled, commas, apostrophes, etc. are announced by VoiceOver.

```swift
// Apostrophes, commas, semicolon, etc are all announced.
Text("Includes punctuation: All the world's a stage, And all the men and women merely players;").speechAlwaysIncludesPunctuation(true)

// The text is simply spoken without punctuation.
Text("Does not include punctuation: All the world's a stage, And all the men and women merely players;").speechAlwaysIncludesPunctuation(false)
```

### `speechSpellsOutCharacters`

When [`speechSpellsOutCharacters`](https://developer.apple.com/documentation/swiftui/text/speechspellsoutcharacters(_:)) is enabled, the text is spoken as individual letters, character by character.

> This is important for text that is not meant to be spoken together, like:
> * An acronym that isn’t a word, like APPL, spoken as “A-P-P-L”.
> * A number representing a series of digits, like 25, spoken as “two-five” rather than “twenty-five”.

```swift
Text("APPL").speechSpellsOutCharacters(true)
Text("125").speechSpellsOutCharacters(true)
```

### `accessibilityHeading`

[`accessibilityHeading`](https://developer.apple.com/documentation/swiftui/text/accessibilityheading(_:)) adds heading level information to the text. The [levels](https://developer.apple.com/documentation/swiftui/accessibilityheadinglevel) go from `h1` to `h6`, and there is an additional [`unspecified`](https://developer.apple.com/documentation/swiftui/accessibilityheadinglevel/unspecified) level.

> Assistive technologies can use this to improve a users navigation through multiple headings.

Users can [use the rotor](https://support.apple.com/guide/iphone/control-voiceover-using-the-rotor-iph3e2e3a6d/17.0/ios/17.0) to select "Headings", then they can jump from one heading to the next, this enables users finding the content they are looking for more easily.

```swift
Text("Heading h1").accessibilityHeading(.h1).accessibilityAddTraits([.isHeader])
```

For the headings to be recognized, I also had to add the [`accessibilityAddTraits`](https://developer.apple.com/documentation/swiftui/view/accessibilityaddtraits(_:)) modifier with the `.isHeader` value.

Even though I expected, I didn't find a way to jump only between headers of the same level, and VoiceOver simply jumps from one heading to the next regardless of their level.

### `accessibilityLabel`

When VoiceOver is supposed to announce an alternative instead of the `Text`'s content, you can use the [`accessibilityLabel`](https://developer.apple.com/documentation/swiftui/text/accessibilitylabel(_:)-64xko). It accepts simple strings and localized strings, too.

```swift
Text("Text with accessibility label").accessibilityLabel("If the text has an accessibility label, only the accessibility label is spoken by VoiceOver, the text itself is skipped.")

Text("Not announced").accessibilityLabel("Announced")
```

### Missing

There are, unfortunately, two modifiers that I couldn't understand how they work, or better put, I couldn't create a demo that shows the modifiers in action:

* [`speechAnnouncementsQueued `](https://developer.apple.com/documentation/swiftui/text/speechannouncementsqueued(_:)): this should control *"whether to queue pending announcements behind existing speech rather than interrupting speech in progress"*. In all examples I created, the queuing never worked and the text was immediately announced as the text was selected.
* [`accessibilityTextContentType `](https://developer.apple.com/documentation/swiftui/text/accessibilitytextcontenttype(_:)): assistive technologies are supposed to *"use this property to choose an appropriate way to output the text"*. Unfortunately, regardless of the accessibility text content type, the tests were always announced the same.

## Technical Design
**IN PROGRESS**

Text Widget API:
```dart
class Text extends StatefulWidget {
    /// Creates a [Text] widget that automatically attempts to localize the given
    /// [localizedTextKey].
    const Text(this.localizedTextKey, {
      this.tableName,
      this.bundle,
      this.comment,
      this.accessibility = defaultTextAccessibility,
    }) : assert(localizedString == null), assert(text == null);
    
    const Text.fromLocalizedString(this.localizedString, {
      this.accessibility = defaultTextAccessibility,
    }) : assert(localizedTextKey == null), assert(text == null);
    
    /// Creates a [Text] widget that displays the given [text] without any localization.
    const Text.verbatim(String text, {
      this.accessibility = defaultTextAccessibility,
    }) : assert(localizedTextKey == null), assert(localizedString == null);

    /// The name of a localized text key, which is used to lookup the actual content that's
    /// displayed by this [Text] widget.
    ///
    /// If no corresponding localized content can be found, the [localizedTextKey] value is
    /// displayed literally as text content.
    final String? localizedTextKey;
    
    /// The localization table name to use for [localizedTextKey] lookup - uses the default
    /// table if not provided.
    // TODO: how does this relate to Flutter's localization system?
    final String? tableName;
    
    /// The bundle containing the strings file for localization - defaults to the main bundle
    /// if not provided.
    // TODO: how does this relate to Flutter's localization system?
    final String? bundle;
    
    /// Contextual information about the combination of the [localizedTextKey] and its
    /// localized value.
    final String? comment;
    
    /// Fully configured, localized text to display as the text content within this [Text] widget.
    final LocalizedStringResource? localizedString;
    
    /// Non-localized text to display as content in this [Text] widget.
    final String? text;
    
    /// The accessibility configuration for this [Text] widget.
    final TextAccessibility accessibility;
}
```

Typography classes and methods, which the `Text` widget requires:

```
class Font extends StatelessWidget {
    const Font(this.font);

    final SwiftUiFont font;
}

class SwiftUiFont {
    static const largeTitle = //
    static const title = //
    static const title2 = //
    static const title3 = //
    static const headline = //
    static const body = //
    static const callout = //
    static const subheadline = //
    static const footnote = //
    static const caption = //
    static const caption2 = //

    const SwiftUiFont.system({...});
    
    const SwiftUiFont.custom({...});
    
    final String? family;
    final FontDesigns? design;
    /// The size of the font, in points, which may change based on the system's
    /// Dynamic Type settings.
    final Points? size; // Note the typedef for Points
    /// The font, relative to which this font will apply [size] when accounting
    /// for Dynamic Type settings.
    ///
    /// If [relativeTo] is `null`, it defaults to the [body] font.
    final SwiftUiFont? relativeTo;
    /// The size of the font, in points, which remains the same regardless of
    /// the system's Dynamic Type settings.
    final Points? fixedSize;
    final FontWeightValue? weight;
    
    // TODO:
}

typedef Points = int;

class FontWeight extends StatelessWidget {
    const FontWeight(this.weight);

    final FontWeights weight;
}

// FIXME: I'm making enums plural so that we can have a modifier widget with the
//        same name. I'm not a fan of this, but I haven't found a less bad
//        alternative.
enum FontWeights {
    ultraLight,
    thin,
    light,
    regular,
    medium,
    semibold,
    bold,
    heavy,
    black;
    
    /// Returns the font-rendering weight number associated with the given 
    /// [FontWeights], e.g., `400` for [regular].
    int get asWeightNumber;
}

class FontDesign extends StatelessWidget {
    const FontDesign(this.design);

    final FontDesigns design;
}

enum FontDesigns {
    default,
    rounded,
    serif,
    monospaced;
}

class FontWidth extends StatelessWidget {
    const FontWidth(this.width);

    final FontWidths width;
}

enum FontWidths {
    compressed,
    condensed,
    standard,
    expanded;
}

enum DynamicTextSizes {
    xSmall,
    small,
    medium,
    large,
    xLarge,
    xxLarge,
    xxxLarge,
    ax1,
    ax2,
    ax3,
    ax4,
    ax5;
}

class Bold extends StatelessWidget {
    const Bold();
}

class Italic extends StatelessWidget {
    const Italic();
}

class Monospaced extends StatelessWidget {
    const Monospaced();
}

class MonospacedDigit extends StatelessWidget {
    const MonospacedDigit();
}

class Uppercase extends StatelessWidget {
    const Uppercase();
}

class Lowercase extends StatelessWidget {
    const Lowercase();
}

enum TextStyles {
    bold,
    italic,
    monospaced,
    monospacedDigit,
    uppercase,
    lowercase;
}

class Underline extends StatelessWidget {
    const Underline();
}

class Strikethrough extends StatelessWidget {
    const Strikethrough();
}

enum TextDecorations {
    underline,
    strikethrough;
}

class TruncationMode extends StatelessWidget {
    const TruncationMode(this.mode);
    
    final TruncationModes mode;
}

enum TruncationModes {
    tail,
    middle,
    head;
}

class AllowsTightening extends StatelessWidget {
    const AllowsTightening(this.allowsTightening);

    final bool allowsTightening;
}

class TextScale extend StatelessWidget {
    const TextScale(this.scale);

    final TextScales scale;
}

enum TextScales {
    default,
    secondary;
}

class MinimumScaleFactor extends StatelessWidget {
    const MinimumScaleFactor(this.scaleFactor);

    final double scaleFactor;
}

class BaselineOffset extends StatelessWidget {
    const BaselineOffset(this.offset);

    final double offset;
}

class Kerning extends StatelessWidget {
    const Kerning(this.kerning);

    final double kerning;
}

class Tracking extends StatelessWidget {
    const Tracking(this.tracking);

    final double tracking;
}

class MultilineTextAlignment extends StatelessWidget {
    const MultilineTextAlignment(this.alignment);
    
    final MultilineTextAlignments alignment;
}

enum MultilineTextAlignments {
    leading,
    center,
    trailing;
}

class LineLimit extends StatelessWidget {
    const LineLimit(this.lineLimit);

    final int? lineLimit;
}

class LineSpacing extends StatelessWidget {
    const LineSpacing(this.spacing);
    
    final double spacing;
}

class ForegroundStyle extends StatelessWidget {
    const ForegroundStyle(this.style);
    
    final ShapeStyle style;
}

class Background extends StatelessWidget {
    const Background(this.style);
    
    final ShapeStyle style;
}

abstract interface class ShapeStyle {
    // TODO: we probably need to define this method in terms of a Canvas, along
    //       with the Paragraph that needs to be painted. TextStyle probably
    //       doesn't cover enough out-of-the-box capabilities.
    TextStyle applyToText();
    
    Widget applyToBackground();
}
class Color implements ShapeStyle {
    static const black = Color(0xFF000000);
    
    const Color(this.rgba);
    
    final int rgba;

    TextStyle applyToText();
    
    Widget applyToBackground();
}

class LinearGradient implements ShapeStyle {
    TextStyle applyToText();
    
    Widget applyToBackground();
}

class AngularGradient implements ShapeStyle {
    TextStyle applyToText();
    
    Widget applyToBackground();
}

class ConicGradient implements ShapeStyle {
    TextStyle applyToText();
    
    Widget applyToBackground();
}

class EllipticalGradient implements ShapeStyle {
    TextStyle applyToText();
    
    Widget applyToBackground();
}

class RadialGradient implements ShapeStyle {
    TextStyle applyToText();
    
    Widget applyToBackground();
}
```

TODO: Add an explicit definition for default system fonts.
On iOS, the environment sets a default system font. Typically, the default is San Francisco, which includes different families: SF Pro, SF Pro Rounded, SF Mono, etc.
We need this font to change, as expected, when moving from iOS to iPadOS to macOS, etc. We also need the concept of an Apple/iOS default to play nice on other platforms. Also, we have a licensing issue - SF font can only be used on Apple devices.

Classes and methods for localization, which the `Text` widget requires.
```dart
class LocalizedStringResource {
    const LocalizedStringResource(this.key, {
      this.defaultValue,
      required this.locale,
      this.table,
      this.bundle,
      this.comment,
    });

    /// The name of a localized text key, which is used to lookup the actual content associated
    /// with this [LocalizedStringResource].
    ///
    /// If no corresponding localized content can be found, the [defaultValue] is used. If no
    /// [defaultValue] is provided, the [key], itself, is used as the localized value.
    final String key;
    
    /// The value to be used for this string when [key] doesn't map to any value in the
    /// given localization table.
    final String? defaultValue;
    
    /// The locale to use for localization lookup for this string.
    final Locale locale;
    
    /// The localization table name to use for [localizedTextKey] lookup - uses the default
    /// table if not provided.
    // TODO: how does this relate to Flutter's localization system?
    final String? table;
    
    /// The bundle containing the strings file for localization - defaults to the main bundle
    /// if not provided.
    // TODO: how does this relate to Flutter's localization system?
    final String? bundle;
    
    /// Contextual information about the combination of the [localizedTextKey] and its
    /// localized value.
    final String? comment;
}

/// DIRECTION: Create an `AttributedString` class using `AttributedText` for implementation.
```

Accessibility classes and functions, which the `Text` widget requires:
```dart
/// The default [TextAccessibility] configuration for a [Text] widget when no accessibility
/// configuration is provided.
const defaultTextAccessibility = TextAccessibility();

class TextAccessibility {
    const TextAccessibility({/*...*/});

    final double speechAdjustedPitch;
    final bool speechAlwaysIncludesPunctuation;
    final bool speechSpellsOutCharacters;
    final AccessibilityHeading accessibilityHeading;
    final Set<AccessibilityTrait> accessibilityTraits;
    final String accessibilityLabel;
    
    // DIRECTION: Include equality override to avoid needless widget rebuilds
}
```