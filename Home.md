---

# UILO – Immediate Mode UI for SFML

UILO is a lightweight, header-only immediate-mode UI library for C++ and SFML. It provides simple, composable layout primitives like rows, columns, buttons, sliders, and text. Everything is declarative, controlled via modifiers and alignment flags.

Licensed under **MPL-2.0**.

---

## Table of Contents

* [Getting Started](#getting-started)
* [Core Concepts](#core-concepts)
* [Modifiers](#modifiers)
* [Containers](#containers)
* [Elements](#elements)
* [Pages](#pages)
* [Event Handling](#event-handling)
* [Ownership Model](#ownership-model)
* [Alignment Flags](#alignment-flags)
* [Factory Functions](#factory-functions)
* [Full Example](#full-example)
* [License](#license)

---

## Getting Started

### Minimal Example

```cpp
#include "UILO.hpp"
using namespace uilo;

int main() {
    UILO app("Example");

    app.addPage({
        page({
            column(Modifier().align(Align::CENTER_X | Align::CENTER_Y), contains{
                button(
                    Modifier()
                        .setfixedWidth(200)
                        .setfixedHeight(80)
                        .setColor(sf::Color::Red)
                        .onClick([] { std::cout << "Clicked!\n"; }),
                    ButtonStyle::Pill,
                    "Click Me",
                    "assets/fonts/OpenSans-Regular.ttf",
                    sf::Color::White
                )
            })
        }),
        "main"
    });

    app.switchToPage("main");

    while (app.isRunning()) {
        app.update();
        app.render();
    }
}
```

---

## Core Concepts

UILO UI is composed of the following:

* **Containers**: Layout primitives like row() and column() to arrange elements.
* **Elements**: UI components like buttons, text, sliders.
* **Modifiers**: Control layout, size, color, alignment, and events.
* **Pages**: A complete screen or view of the UI.
* **Factory Functions**: Create containers and elements declaratively.
* **Event Hooks**: Functions like .onClick() handle interactions.

---

## Modifiers

### Size Modifiers

* .setWidth(float) – Relative width (0 to 1, percentage of parent).
* .setHeight(float) – Relative height.
* .setfixedWidth(float) – Fixed width in pixels.
* .setfixedHeight(float) – Fixed height in pixels.

### Alignment

* .align(Align::...) – Combine multiple flags with |.

Example:

cpp
.align(Align::CENTER_X | Align::CENTER_Y)



### Color

* .setColor(sf::Color) – Background color.

### Visibility

* .setVisible(bool) – Show or hide the element.

### Click Events

* .onClick([] { /* callback */ }) – Attach a click handler.

---

## Containers

| Container  | Description                           |
| ---------- | ------------------------------------- |
| row()    | Horizontal container for elements     |
| column() | Vertical container for elements       |
| spacer() | Fills empty space (push or pad items) |

### Container Example

```cpp
row(
    Modifier().setWidth(1.0f),
contains{
    button(...),
    spacer(Modifier().setfixedWidth(16)),
    button(...)
});
```

---

## Elements

### Button

A clickable button.

```cpp
button(
    Modifier()
        .setfixedWidth(128)
        .setfixedHeight(64)
        .setColor(sf::Color::Red)
        .onClick([] { std::cout << "Button Pressed\n"; }),
    ButtonStyle::Pill,
    "Label",
    "assets/fonts/OpenSans-Regular.ttf",
    sf::Color::White
);
```

### Text

Display a label.

```cpp
text(
    Modifier().setHeight(0.1f),
    "Hello World",
    "assets/fonts/OpenSans-Regular.ttf"
);
```

### Slider

A vertical slider.

```cpp
slider(
    Modifier()
        .setfixedWidth(16)
        .setHeight(0.75),
    sf::Color::White,  // Knob color
    sf::Color::Black,  // Track color
    "slider_id"
);
```

---

## Pages

A page represents a complete screen.

```cpp
auto mainPage = page({
    column(Modifier(), contains{
        text(...),
        button(...),
        row(...),
    })
});

app.addPage({ mainPage, "main" });
app.switchToPage("main");
```

---

## Event Handling

* Buttons handle click events with .onClick().
* Sliders respond to mouse dragging.
* UILO automatically routes window events, mouse clicks, and input.

**Your main loop must include both update and render:**

```cpp
while (app.isRunning()) {
    app.update();
    app.render();
}
```

---

## Ownership Model

* No manual memory management is required.
* UILO manages elements internally.
* Elements are destroyed when:

  * A page is cleared.
  * The app exits.
* No use-after-free or dangling pointers.

---

## Alignment Flags

| Flag              | Description                  |
| ----------------- | ---------------------------- |
| Align::LEFT     | Align to left (X axis start) |
| Align::CENTER_X | Align to horizontal center   |
| Align::RIGHT    | Align to right (X axis end)  |
| Align::TOP      | Align to top (Y axis start)  |
| Align::CENTER_Y | Align to vertical center     |
| Align::BOTTOM   | Align to bottom (Y axis end) |

Flags are bitmasks and can be combined:

```cpp
.align(Align::CENTER_X | Align::CENTER_Y)
```

---

## Factory Functions

| Function   | Description          |
| ---------- | -------------------- |
| row()    | Horizontal container |
| column() | Vertical container   |
| spacer() | Empty space          |
| button() | Clickable button     |
| text()   | Text label           |
| slider() | Vertical slider      |
| page()   | Top-level UI page    |

---

## Full Example

```cpp
UILO ui("MULO", {{
    page({
        column(Modifier(), contains{

            // Toolbar Row
            row(
                Modifier().setWidth(1.f).setfixedHeight(64).setColor(sf::Color(200, 200, 200)),
            contains{
                spacer(Modifier().setfixedWidth(16).align(Align::LEFT)),

                button(
                    Modifier()
                        .align(Align::LEFT | Align::CENTER_Y)
                        .setHeight(0.75f)
                        .setfixedWidth(96)
                        .setColor(sf::Color::Red)
                        .onClick([] { std::cout << "Load\n"; }),
                    ButtonStyle::Pill,
                    "Load",
                    "assets/fonts/OpenSans-Regular.ttf",
                    sf::Color(230, 230, 230)
                ),

                spacer(Modifier().setfixedWidth(16).align(Align::CENTER_X)),

                button(
                    Modifier()
                        .align(Align::RIGHT | Align::CENTER_Y)
                        .setHeight(0.75f)
                        .setfixedWidth(96)
                        .setColor(sf::Color::Red)
                        .onClick([] { std::cout << "Save\n"; }),
                    ButtonStyle::Pill,
                    "Save",
                    "assets/fonts/OpenSans-Regular.ttf",
                    sf::Color::White
                ),

                spacer(Modifier().setfixedWidth(16).align(Align::RIGHT)),
            }),

            // Main Content
            row(Modifier().setWidth(1.f).setHeight(1.f), contains{

                // Sidebar
                column(
                    Modifier()
                        .align(Align::LEFT)
                        .setfixedWidth(256)
                        .setColor(sf::Color(155, 155, 155)),
                contains{
                    // Sidebar items here
                }),

                // Central Panel
                row(
                    Modifier().setWidth(1.f).setHeight(1.f).setColor(sf::Color(100, 100, 100)),
                contains{
                    column(Modifier(), contains{

                        // Bottom Control Row
                        row(
                            Modifier()
                                .setColor(sf::Color(120, 120, 120))
                                .setfixedHeight(96)
                                .align(Align::BOTTOM),
                        contains{
                            row(
                                Modifier()
                                    .align(Align::RIGHT)
                                    .setfixedWidth(150)
                                    .setColor(sf::Color(155, 155, 155)),
                            contains{
                                spacer(Modifier().setfixedWidth(16).align(Align::LEFT)),

                                text(
                                    Modifier()
                                        .setColor(sf::Color(25, 25, 25))
                                        .setfixedWidth(0.5)
                                        .setHeight(0.25)
                                        .align(Align::CENTER_Y),
                                    "Master",
                                    "assets/fonts/OpenSans-Regular.ttf"
                                ),

                                slider(
                                    Modifier()
                                        .setfixedWidth(16)
                                        .setHeight(0.75)
                                        .align(Align::RIGHT | Align::CENTER_Y),
                                    sf::Color::White,
                                    sf::Color::Black,
                                    "master_slider"
                                ),

                                spacer(Modifier().setfixedWidth(16).align(Align::RIGHT)),
                            }),
                        })
                    })
                })
            }),

            // Bottom Transport Buttons
            row(
                Modifier()
                    .setWidth(1.f)
                    .setfixedHeight(256)
                    .setColor(sf::Color(200, 200, 200))
                    .align(Align::BOTTOM),
            contains{
                button(
                    Modifier()
                        .align(Align::CENTER_X | Align::CENTER_Y)
                        .setfixedWidth(256)
                        .setfixedHeight(128)
                        .setColor(sf::Color::Red),
                    ButtonStyle::Pill,
                    "KICK",
                    "assets/fonts/OpenSans-Regular.ttf",
                    sf::Color(230, 230, 230)
                ),
                spacer(Modifier().setfixedWidth(16).align(Align::CENTER_X)),
                button(
                    Modifier()
                        .align(Align::CENTER_X | Align::CENTER_Y)
                        .setfixedWidth(256)
                        .setfixedHeight(128)
                        .setColor(sf::Color::Red),
                    ButtonStyle::Pill,
                    "SNARE",
                    "assets/fonts/OpenSans-Regular.ttf",
                    sf::Color(230, 230, 230)
                ),
            }),

        })
    }), "base"
}});
```

---