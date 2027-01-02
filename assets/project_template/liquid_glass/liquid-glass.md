# Liquid Glass on iPhone and iPad

The glass look of iOS 26, drawn with the package [g1455](https://pub.dev/packages/g1455). This project was created with
it: the code is there and works, nothing on the screens uses it yet.

| Where | What it is |
|---|---|
| `lib/_core/glass/glass_setting.dart` | `hasGlass`, the one place that says which devices have glass; `GlassSetting`, whether it is glass or opaque now |
| `lib/_core/glass/glass_panels_host.dart` | `GlassPanelsHost`, above the navigator in `lib/initialization/widget/app.dart` |
| `lib/_core/glass/floating_glass.dart` | `FloatingGlass`, the piece of glass everything that floats is made of; `isGlassOf(context)` |
| `lib/_core/glass/clear_of_glass.dart` | `ClearOfGlass`, around the rows of a list that scrolls under glass |
| `ios/Runner/AppDelegate.swift` | `GlassConditions`, tells Dart about Reduce Transparency and a weak chip |
| `test/_core/glass/glass_test.dart` | When it is glass and when not |
| `test/_core/glass/fake_glass_platform.dart` | `FakeGlassPlatform`, which plays the iPhone in a test |

In a monorepo these are in the folder of the app.

## Before you write

1. **Read the guide of the package in the version this project has.** It is a skill for agents and ships inside the
   package: `skills/g1455/SKILL.md`, with a page for every widget in `references/`. The folder of the package is the
   `rootUri` of `g1455` in `.dart_tool/package_config.json` (at the root of the repository); with the Dart MCP server
   read `package-root:g1455/skills/g1455/SKILL.md`. Do not guess the names of widgets and parameters.
2. **Where the skill and this file differ, this file wins.** The skill begins with a host of its own and waits for the
   shaders before the first frame; here the host is there, and the first frame is opaque.
3. **Look at the version** in `pubspec.lock`. The project got the newest one when it was created, and the code was
   written with 0.5.0. The package is at 0.x: its API changes between minor versions, so read its
   [changelog](https://pub.dev/packages/g1455/changelog) before every upgrade, and run the tests after it.

## Rules

- **Flutter does not draw Liquid Glass by itself.** The glass here is drawn by shaders in Flutter, so it does not need
  iOS 26, and it will not change when Apple changes its own.
- **Only on iPhone and iPad.** Android, the Mac, Windows, Linux and the web keep their look, and nothing of glass is
  built there. `hasGlass` decides, never a `Platform.isIOS` in a widget. Pictures taken before and after prove that the
  others did not change.
- **Glass is for what floats over the content**: tabs, buttons at the top, a small player, menus, sheets, questions.
  Never for the content itself: no glass cards, rows, covers or page backgrounds.
- **No glass on glass.** Buttons that stand together share one piece.
- **Something must scroll under it.** Over one flat colour glass is a grey box. Lists and text run to the edge of the
  window, and the last item can still be scrolled clear of the panels.
- **Every piece has an opaque form** of the same shape, size and place. It is the one that is shown until iOS has
  answered and the shaders are loaded. See "Glass or opaque".
- **Text on glass is ink, never grey and never red.** Any picture may pass behind it. The contrast is at least 4.5:1
  over a black page and over a white one, by day and at night.
- **No `Opacity`, `FadeTransition`, `ColorFiltered` or `ImageFiltered` around glass**: it disappears. Let it come and
  go with `GlassSurface.materialize`.
- **Show a picture to the owner before the code.** How much glass there is, is a question of taste: draw two
  variants, by day and at night.
- **A simulator is not enough.** It shows neither the speed, nor the battery, nor the glaring rim. See "Check".

## Open bugs of the package

As of 2 January 2027 and version 0.5.0. Look whether they are closed before you keep a way around them.

| Bug | What one sees | What to do |
|---|---|---|
| [54](https://github.com/PlugFox/g1455/issues/54) | On an iPhone a glaring white line around light glass. The shader adds white to white, and a screen with wide colour shows more than white. A simulator does not show it | The rim of the package is off in `GlassPanelsHost`, and `FloatingGlass` draws its own over the glass. Do the same with any other widget of the package, or keep its rim and turn wide colour off, see below |
| [51](https://github.com/PlugFox/g1455/issues/51) | A `GlassBackdrop` and live glass under one host draw a new frame for ever, also when nothing moves. Mended after 0.5.0 | Use `GlassBackdrop` only on a screen where all glass stands in it |
| [50](https://github.com/PlugFox/g1455/issues/50) | Text garbled on Android when glass, or its blur, reaches past the edge of the window. The code is the same on iOS | Keep glass 8 or more from every edge of the window; panels look best at 16 |

**Another way around bug 54**: `FLTEnableWideGamut` set to `false` in `ios/Runner/Info.plist`. The screen then shows
nothing brighter than white, and the package may keep its own rim, which is half of what makes glass look like glass.
The price: photographs lose the colours outside sRGB. This follows from how the layer of Flutter stores colour and was
not seen on a real iPhone: look there first.

**With the rim off in the host** two things go with it. The light of a press on `GlassButton`, `GlassButtonGroup` and
`GlassStepper` is not seen: give them `pressedOverlay`. And a `finish` named on the host stops `GlassAdaptive`: the
glass no longer turns light or dark after what is under it.

A fork is the last resort. First look for a way around in your own widgets, then report the bug to the author.

`FloatingGlass` is made of `GlassSurface`. The package also has ready widgets (`GlassTabBar`, `GlassAlert`,
`GlassScrollEdge` and more, see the next section). Before you keep one, see it at night, with large text, and over a
white and a black picture.

## Which widget for what

Take the ready widget before you build one from `GlassSurface`: it has the sizes, the movement and the semantics of iOS.

| For | Widget |
|---|---|
| Tabs at the bottom, a round button beside them, a small player above them | `GlassScaffold` with `GlassTabBar` (`trailingAction`, `bottomAccessory`) |
| A title and buttons at the top | `GlassBar`, `GlassToolbarItem` |
| One button; several that stand together | `GlassButton`; `GlassButtonGroup`, one piece and one picture of the page |
| A number on a button | `GlassBadge` |
| A switch, a slider, plus and minus, two to five choices, the dots of pages | `GlassSwitch`, `GlassSlider`, `GlassStepper`, `GlassSegmentedControl`, `GlassPageControl` |
| A search page; a field that floats over a map | `GlassSearchBar`; `GlassTextField` |
| A menu of a button; a small panel of a button | `GlassMenuAnchor`; `GlassPopoverAnchor` |
| A question; a form | `showGlassDialog` with `GlassAlert`; `showGlassSheet` with `GlassSheetDetent` |
| A card that floats over a map or a picture | `GlassCard`; never for the rows of a list |
| Drops that run together when they come near | `GlassGroup` with a `spacing` |
| Two pieces that stay apart and have one skin | `GlassUnion` |
| A button that flows into a panel | `GlassMorph` |
| A lens | `GlassSurface` with `GlassOptics(zoom: …)`, in `GlassAbove`, in `GlassTravel` |
| The soft edge of a list under a bar | `GlassScrollEdge`; `GlassScaffold` has it as `scrollEdge` |
| Corners inside a card that fit those of the card | `GlassConcentric.borderRadius` |

## To look like the glass of iOS

- **Leave the finish of the host unnamed and give it `GlassAdaptive`.** Each bar then turns light over light and dark
  over dark by itself. Give the host `backdrop: colorScheme.surface` too, or the opaque form is too dark.
- **Over a picture that fills the screen take clearer glass**: little tint, a blur of 1 to 2. Regular glass looks like
  milk there. Set it once for the page with a `GlassTheme`, with `richBackdrop: true` and a `minLabelContrast`: 4.5
  (`kTextContrastAA`) where words are, 3 where there are only icons. The package makes the glass as dark as that needs,
  and all ink on the page has one colour.
- **`GlassFinish.clear` and `GlassFinish.frosted` end up as the same grey there**: both begin with one thin white tint, and
  the contrast asked for darkens both alike. Where a person chooses the material, give each a tint of its own: dark and
  thin for clear, white and about half for frosted, with black ink.
- **Glass without words is `labelled: false`**, or it is made darker for words that are not there. A lens needs it.
- **Do not name `GlassTabBar.activeColor`** with adaptive glass: your colour stays as it is when the bar turns dark.
  Without it the bar takes the blue of iOS for the side it is on.
- **The large title scrolls with the list.** Only the buttons stay, each group on its own piece.
- **Set letters closer.** The styles of Material spread them: `letterSpacingFactor: 0, letterSpacingDelta: -.3` in
  `TextTheme.apply` comes near to what iOS does.
- **Say the colour of the clock yourself** when a page has no `AppBar`: an `AnnotatedRegion<SystemUiOverlayStyle>`,
  chosen by what is under it: the page, or a light or a dark picture.
- **Show glass over something that has detail.** What makes it glass is how it bends edges: coasts, letters, leaves.
  Over sky alone even good glass is a tinted circle.

## Glass or opaque

| When | Who tells | What is drawn |
|---|---|---|
| Not an iPhone or iPad | `hasGlass` | The page as it always was: no panel floats |
| iOS has not answered yet, or the shaders are not loaded or failed | `GlassSetting` | Opaque panels |
| Reduce Transparency is on | Swift: Flutter does not tell of it | Opaque, at once, without a restart |
| Increase Contrast is on | `MediaQuery.highContrastOf` | Opaque, with a line of 2 in the colour of the text |
| The phone is weak | Swift | Opaque |
| Otherwise | | Glass |

**Weak** is a graphics chip below `MTLGPUFamily.apple5`, older than the A12 of 2018: among others the iPhone 8 and X
([Metal Feature Set Tables](https://developer.apple.com/metal/Metal-Feature-Set-Tables.pdf)). The limit is a choice, not
a measurement. An old phone gets opaque panels, not another app.

The package decides none of this by itself. `pinned` of its `GlassTierPolicy` overrules the person's setting: never
ship it.

There is one host, and it stands above the navigator: menus, sheets and questions are built in the overlay of the
navigator, and a host inside a page does not reach them. Nothing waits for `GlassSetting.start()`.

## Sizes

What worked, in logical pixels:

| What | Size |
|---|---|
| Round button | 48, icon 24 |
| Several buttons in one capsule | 53 × 48 each, radius 24 |
| From the edges | 16 from the sides, 6 below the status bar; 14 from the top where there is no status bar |
| Panel at the bottom | 64 high at least, radius 32 |
| Small title between the buttons | 17, weight 600 |

A menu, a sheet or a question opens over any page and holds small text: it needs denser glass than a button, with more
tint and more blur. How much, the contrast decides.

## A page under glass

An example to begin with. It is not in the project.

```dart
// glass_page.dart
import 'package:{{package}}/_core/glass/clear_of_glass.dart';
import 'package:{{package}}/_core/glass/floating_glass.dart';
import 'package:material_ui/material_ui.dart';

/// A list over the whole window, with buttons over its top and tabs over its bottom. Build it only where
/// `hasGlass`: elsewhere there is no host above it, and the page keeps the layout it had.
class GlassPage extends StatelessWidget {
  const GlassPage({required this.buttons, required this.tabs, required this.rows, super.key});

  final Widget buttons;
  final Widget tabs;
  final List<Widget> rows;

  @override
  Widget build(BuildContext context) => Scaffold(
    // The body goes on under the tabs and is told their height as the padding at the bottom.
    extendBody: true,
    bottomNavigationBar: SafeArea(
      minimum: const EdgeInsets.fromLTRB(16, 0, 16, 16),
      child: FloatingGlass(radius: 32, child: tabs),
    ),
    body: Builder(
      builder: (context) {
        final inset = MediaQuery.paddingOf(context);
        final buttonsEnd = inset.top + 6 + 48;
        return Stack(
          children: <Widget>[
            ListView(
              padding: EdgeInsets.only(top: buttonsEnd + 14, bottom: inset.bottom + 12),
              children: <Widget>[
                for (final row in rows)
                  ClearOfGlass(top: buttonsEnd + 14, bottom: inset.bottom + 12, child: row),
              ],
            ),
            _TopEdge(buttonsEnd: buttonsEnd),
            Positioned(
              top: inset.top + 6,
              right: 16,
              child: FloatingGlass(child: buttons),
            ),
          ],
        );
      },
    ),
  );
}

/// What scrolls fades away behind the buttons, in the colour of the page.
class _TopEdge extends StatelessWidget {
  const _TopEdge({required this.buttonsEnd});

  final double buttonsEnd;

  static void _nothing() {}

  @override
  Widget build(BuildContext context) {
    final color = Theme.of(context).colorScheme.surface;
    final isGlass = isGlassOf(context);
    return GestureDetector(
      // A tap that misses a button opens nothing under it, and a finger that moves still scrolls.
      behavior: HitTestBehavior.translucent,
      excludeFromSemantics: true,
      onTap: _nothing,
      child: IgnorePointer(
        child: SizedBox(
          height: buttonsEnd + (isGlass ? 41 : 11),
          width: double.infinity,
          child: DecoratedBox(
            decoration: BoxDecoration(
              color: isGlass ? null : color,
              gradient: isGlass
                  ? LinearGradient(
                      begin: Alignment.topCenter,
                      end: Alignment.bottomCenter,
                      colors: <Color>[
                        color.withValues(alpha: .8),
                        color.withValues(alpha: .6),
                        color.withValues(alpha: 0),
                      ],
                    )
                  : null,
            ),
          ),
        ),
      ),
    );
  }
}
```

- **Tell the pages what is covered** through `MediaQuery.padding`. `extendBody` does it for the bottom. Whatever
  ignores that inset ends up under the panels: lists, footers, messages, menus.
- **A page that chooses its layout by height** takes the panels off `constraints.maxHeight` first.
- **The Tab key and a screen reader** scroll a list only to its own edge, which is under the glass. `ClearOfGlass`
  makes the list stop clear of it. It belongs around headings too, and a heading needs a node of its own:
  `Semantics(container: true)` inside it.
- **The fade grows with the scroll**: none at rest, whole after 40. Else a page that does not scroll looks dimmed.
- **If a long press or a right click opens a menu of a row**, take those in `_TopEdge` as well. Do not take them
  where no menu is: a finger that rested there first would no longer scroll.
- **Wide windows** (an iPad, a phone on its side, a foldable) are decided by the size of the window, never by the
  model. Tabs at the side are not glass: nothing scrolls under them.

## Traps

- **Words on a question, a menu or a popover are underlined in yellow** when no text style stands above the navigator:
  these have no `Material` around them. Put a `DefaultTextStyle` around the host in the `builder` of `MaterialApp`.
- **A bare `GlassSurface`, `GlassGroup`, `GlassMorph` and a sheet do not colour what is on them.** Take the ink from
  `GlassTheme.of(context).legibility().label`, with a context below the theme of that glass, and give it to
  `DefaultTextStyle` and `IconTheme`. The ready buttons and bars do it themselves.
- **Glass takes no touches.** A `GestureDetector` around a `GlassSurface` without words needs `HitTestBehavior.opaque`,
  or the finger moves the page under it.
- **`GlassUnion` stretches over the space between its pieces.** Pieces that touch stay two circles: leave 8 to 12
  between them.
- **`GlassFade.vertical` is whole at `from` and gone after `extent`.** A negative `extent` goes upwards. A `GlassGroup`
  ignores a fade.
- **A button of `GlassAlert` holds one line.** Keep it to a word or two: "Keep", "Cancel", not the name of the action
  again.
- **A panel in the overlay does not rebuild with the page.** What changes in a `popoverBuilder` needs a
  `ListenableBuilder` inside it.
- **Glass that comes and goes in a `Stack`** makes the pieces after it lose their state. Give each that stays a key.
- **`GlassMorph` needs a parent with the same alignment**, and glass that moves needs a `GlassTravel` of one size around
  all the way: else every step takes a new picture of the page.
- **Under glass a thing that moves costs a picture in every frame**, also inside `GlassProxy.hidden` and `.replace`. No
  spinner and no playing animation behind a bar.
- **A lens over an `InteractiveViewer`**: a matrix you build for its controller scales z as well
  (`Matrix4.diagonal3Values(k, k, k)`), because the viewer measures the largest of the three.
- **Large text in a piece that has one size** (a drop, a round button): cap it with `MediaQuery.withClampedTextScaling`
  and say the whole in `Semantics`.
- **Glass sees all that was painted before it**, also the shadow and the words of its neighbours, and shows them a
  second time. They stand in a `GlassProxy.hidden`.
- **What opens from a button on glass takes the button's theme along**, where grey is ink. Give `showDialog`,
  `showModalBottomSheet` and menus the context of the navigator.
- **A button that is off cannot be grey on glass.** Make its picture faint: `Opacity` of 0.4 around the icon, inside the
  glass.
- **A message about a failure has an opaque plate.** Red cannot be read over every picture.
- **Pages that are kept but not seen** (`IndexedStack`) still have their glass read in every frame. Build the glass only
  where `Visibility.of(context)` is true.
- **A video, a map or a platform view leaves a hole** in the glass over it. Put it in `GlassProxy.replace` with a
  stand-in.
- **The glass comes one frame late**: the page is read after it was drawn. That is why it starts opaque.
- **Turning the phone may move a page with a `GlobalKey`.** A `Semantics` around it on one layout and not on the
  other makes Flutter fail in every frame. Keep the wrapper inside the key, and always there.
- **A thin line under the status bar** with Reduce Transparency on is drawn by iOS 26, and only while a screen reader
  or a program that reads the screen is on.
- **A tap on the status bar scrolls nothing in a simulator**, in any Flutter app with a list. Try it on a phone.

## Tests

A widget test on a computer draws no real glass, but it sees which form was built. The shaders never load under the
clock of a test, so a test takes its setting from `startedGlassSetting(FakeGlassPlatform())`. The
first frame of glass has no picture of the page yet: pump once more.

Worth a test for every page with glass:

- Nothing of glass is built on Android and the Mac.
- The last row can be scrolled clear of the panels, and so can what the Tab key and a screen reader go to. Ask the
  semantics nodes, as a screen reader does, not the text in them.
- A tap between the buttons and beside them opens nothing.
- The words of a question are not underlined, and words on a bare piece of glass have its ink: read the colour from the
  `RenderParagraph`, not from the `Text`.
- A finger that drags a piece of glass moves it, and not the page.
- The contrast of every text on glass over a black and a white page, by day and at night.
- Large text, each size of window, and turning the phone while the list is scrolled.

## Check

**In a simulator**, by hand: scroll under every panel slowly and fast, by day and at night, with the largest text,
with Reduce Transparency and Increase Contrast turned on while the app is open, on its side, on an iPad in a
narrow window.

**That it rests when nothing moves.** `GlassProxyScope` of `package:g1455/glass_diagnostics.dart` counts the
pictures taken (`snapshots`). On a page that stands still the count does not grow. That library is for tests and
measuring, not for the app.

**On a real iPhone**, before the first release: no white line around the panels, no stutter in a long list, the heat and
the battery after half an hour, a tap on the status bar, VoiceOver from the title to the last row. The code of this
project was seen in simulators with iOS 27 only, neither on a real iPhone nor on iOS 15 to 18.

## The first glass

1. Ask the owner which screens get glass, and show them pictures of two variants.
2. Begin with one place, the tabs. Show it in a simulator.
3. Then one task for each: the top of the pages, menus and questions, sheets.
4. After each: pictures of Android and the Mac before and after, tests, the list under "Check".
5. Write down what you chose for each kind of window, and why, in a document of the app.

Apple on where glass belongs: [Materials](https://developer.apple.com/design/human-interface-guidelines/materials).
