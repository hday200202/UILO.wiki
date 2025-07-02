<hr>
<h1>UILO Wiki</h1>
<p>UILO is a lightweight immediate-mode UI framework for SFML. It provides a composable system of containers, elements, and modifiers for building GUIs with minimal friction and maximum clarity.</p>
<hr>
<h2>Contents</h2>
<ul>
<li>
<p><a href="#getting-started">Getting Started</a></p>
</li>
<li>
<p><a href="#core-concepts">Core Concepts</a></p>
</li>
<li>
<p><a href="#detailed-examples">Detailed Examples</a></p>
</li>
<li>
<p><a href="#modifiers">Modifiers</a></p>
</li>
<li>
<p><a href="#containers">Containers</a></p>
</li>
<li>
<p><a href="#elements">Elements</a></p>
</li>
<li>
<p><a href="#pages">Pages</a></p>
</li>
<li>
<p><a href="#event-handling">Event Handling</a></p>
</li>
<li>
<p><a href="#ownership-model">Ownership Model</a></p>
</li>
<li>
<p><a href="#factory-functions">Factory Functions</a></p>
</li>
<li>
<p><a href="#alignment-flags">Alignment Flags</a></p>
</li>
<li>
<p><a href="#license">License</a></p>
</li>
</ul>
<hr>
<h2>Getting Started</h2>
<h3>Minimal Example</h3>
<pre><code class="language-cpp">#include "UILO.hpp"

using namespace uilo;

int main() {
    UILO app("Minimal");

    app.addPage({
        page({
            column(Modifier().align(Align::CENTER_X | Align::CENTER_Y), contains{
                button(
                    Modifier().setfixedWidth(200).setfixedHeight(80).setColor(sf::Color::Red)
                        .onClick([] { std::cout &lt;&lt; "Clicked!\n"; }),
                    ButtonStyle::Pill,
                    "Click Me",
                    "assets/fonts/OpenSans-Regular.ttf",
                    sf::Color::White
                )
            })
        }),
        "main"
    });

    while (app.isRunning()) {
        app.update();
        app.render();
    }
}
</code></pre>
<hr>
<h2>Core Concepts</h2>
<h3>Layout Is Everything</h3>
<p>UI in UILO is structured through nesting <strong>containers</strong> (<code>row</code>, <code>column</code>) with optional <strong>spacers</strong> and <strong>elements</strong> (<code>button</code>, <code>text</code>, <code>slider</code>).</p>
<p>Every layout is built from:</p>
<ul>
<li>
<p><strong>Modifiers</strong>: Size, alignment, color, interactivity.</p>
</li>
<li>
<p><strong>Containers</strong>: Rows, columns, and spacers to control positioning.</p>
</li>
<li>
<p><strong>Elements</strong>: Interactive or visual UI components.</p>
</li>
<li>
<p><strong>Pages</strong>: Top-level UI views.</p>
</li>
</ul>
<hr>
<h2>Detailed Examples</h2>
<h3>Example: Basic Toolbar with Buttons</h3>
<pre><code class="language-cpp">auto toolbar = row(
    Modifier().setWidth(1.f).setfixedHeight(64).setColor(sf::Color(200, 200, 200)),
contains{
    spacer(Modifier().setfixedWidth(16).align(Align::LEFT)),

    button(
        Modifier().align(Align::LEFT | Align::CENTER_Y)
            .setHeight(0.75f)
            .setfixedWidth(96)
            .setColor(sf::Color::Red)
            .onClick([] { std::cout &lt;&lt; "Load\n"; }),
        ButtonStyle::Pill,
        "Load",
        "assets/fonts/OpenSans-Regular.ttf",
        sf::Color(230, 230, 230)
    ),

    spacer(Modifier().setfixedWidth(16).align(Align::CENTER_X)),

    button(
        Modifier().align(Align::RIGHT | Align::CENTER_Y)
            .setHeight(0.75f)
            .setfixedWidth(96)
            .setColor(sf::Color::Red)
            .onClick([] { std::cout &lt;&lt; "Save\n"; }),
        ButtonStyle::Pill,
        "Save",
        "assets/fonts/OpenSans-Regular.ttf",
        sf::Color::White
    ),

    spacer(Modifier().setfixedWidth(16).align(Align::RIGHT)),
});
</code></pre>
<h3>Example: Full UI Layout</h3>
<pre><code class="language-cpp">UILO ui("MULO", {{
    page({
        column(Modifier(), contains{
            // Toolbar
            toolbar,

            // Main Content
            row(Modifier().setWidth(1.f).setHeight(1.f), contains{
                // Sidebar
                column(
                    Modifier().align(Align::LEFT)
                        .setfixedWidth(256)
                        .setColor(sf::Color(155, 155, 155)),
                    contains{
                        // Sidebar contents here
                    }
                ),

                // Main Viewport
                row(
                    Modifier().setWidth(1.f).setHeight(1.f).setColor(sf::Color(100, 100, 100)),
                contains{
                    column(Modifier(), contains{
                        // Bottom Panel
                        row(
                            Modifier().setColor(sf::Color(120, 120, 120))
                                .setfixedHeight(96)
                                .align(Align::BOTTOM),
                        contains{
                            // Master Fader
                            row(
                                Modifier().align(Align::RIGHT)
                                    .setfixedWidth(150)
                                    .setColor(sf::Color(155, 155, 155)),
                            contains{
                                spacer(Modifier().setfixedWidth(16).align(Align::LEFT)),

                                text(
                                    Modifier().setColor(sf::Color(25, 25, 25))
                                        .setfixedWidth(0.5)
                                        .setHeight(0.25)
                                        .align(Align::CENTER_Y),
                                    "Master",
                                    "assets/fonts/OpenSans-Regular.ttf"
                                ),

                                slider(
                                    Modifier().setfixedWidth(16).setHeight(0.75)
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

            // Transport Bar
            row(
                Modifier().setWidth(1.f).setfixedHeight(256)
                    .setColor(sf::Color(200, 200, 200))
                    .align(Align::BOTTOM),
            contains{
                button(
                    Modifier().align(Align::CENTER_X | Align::CENTER_Y)
                        .setfixedWidth(256).setfixedHeight(128)
                        .setColor(sf::Color::Red),
                    ButtonStyle::Pill,
                    "KICK",
                    "assets/fonts/OpenSans-Regular.ttf",
                    sf::Color(230, 230, 230)
                ),
                spacer(Modifier().setfixedWidth(16).align(Align::CENTER_X)),
                button(
                    Modifier().align(Align::CENTER_X | Align::CENTER_Y)
                        .setfixedWidth(256).setfixedHeight(128)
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
</code></pre>
<hr>
<h2>Modifiers</h2>
<p>Modifiers control size, alignment, appearance, and interactivity.</p>
<h3>Size</h3>
<ul>
<li>
<p><code>setWidth(float percent)</code> – relative to parent (0.0 to 1.0).</p>
</li>
<li>
<p><code>setHeight(float percent)</code></p>
</li>
<li>
<p><code>setfixedWidth(float pixels)</code> – absolute width.</p>
</li>
<li>
<p><code>setfixedHeight(float pixels)</code></p>
</li>
</ul>
<h3>Alignment</h3>
<p>Use bitmask flags:</p>
<pre><code class="language-cpp">align(Align::CENTER_X | Align::CENTER_Y);
</code></pre>
<h3>Colors</h3>
<ul>
<li>
<p><code>setColor(sf::Color)</code></p>
</li>
<li>
<p>Transparency respected (alpha channel affects rendering).</p>
</li>
</ul>
<h3>Visibility</h3>
<ul>
<li>
<p><code>setVisible(bool)</code></p>
</li>
</ul>
<h3>Events</h3>
<ul>
<li>
<p><code>onClick([] { ... });</code> — click callback.</p>
</li>
</ul>
<hr>
<h2>Containers</h2>

Container | Description
-- | --
row() | Horizontal layout
column() | Vertical layout
spacer() | Empty space to push or pad elements


<p>Combine with <code>|</code> operator.</p>
<hr>
<h2>License</h2>
<p>UILO is licensed under the <strong>Mozilla Public License 2.0 (MPL-2.0)</strong>.</p>
<hr>
<p>If you want, I can write this as separate wiki articles (<code>Modifiers.md</code>, <code>Containers.md</code>, <code>Examples.md</code>, etc.), or dump it directly into a <code>README.md</code> if that’s what you prefer. Want it split out, or unified?</p></body></html>Perfect. That's exactly the kind of real-world example I was missing. This helps frame how people will actually structure layouts with UILO—nested containers, balanced spacers, and explicit pixel-perfect control alongside flexible percentage-based sizing.

I'll write an expanded wiki draft that includes deeper, practical examples like this. It won’t just explain what a function does—it’ll show *why* you’d use it in a layout and how it fits into realistic UI hierarchies.

---

# UILO Wiki

UILO is a lightweight immediate-mode UI framework for SFML. It provides a composable system of containers, elements, and modifiers for building GUIs with minimal friction and maximum clarity.

---

## Contents

* [[Getting Started](https://github.com/hday200202/UILO/wiki/Home/_edit#getting-started)](#getting-started)
* [[Core Concepts](https://github.com/hday200202/UILO/wiki/Home/_edit#core-concepts)](#core-concepts)
* [[Detailed Examples](https://github.com/hday200202/UILO/wiki/Home/_edit#detailed-examples)](#detailed-examples)
* [[Modifiers](https://github.com/hday200202/UILO/wiki/Home/_edit#modifiers)](#modifiers)
* [[Containers](https://github.com/hday200202/UILO/wiki/Home/_edit#containers)](#containers)
* [[Elements](https://github.com/hday200202/UILO/wiki/Home/_edit#elements)](#elements)
* [[Pages](https://github.com/hday200202/UILO/wiki/Home/_edit#pages)](#pages)
* [[Event Handling](https://github.com/hday200202/UILO/wiki/Home/_edit#event-handling)](#event-handling)
* [[Ownership Model](https://github.com/hday200202/UILO/wiki/Home/_edit#ownership-model)](#ownership-model)
* [[Factory Functions](https://github.com/hday200202/UILO/wiki/Home/_edit#factory-functions)](#factory-functions)
* [[Alignment Flags](https://github.com/hday200202/UILO/wiki/Home/_edit#alignment-flags)](#alignment-flags)
* [[License](https://github.com/hday200202/UILO/wiki/Home/_edit#license)](#license)

---

## Getting Started

### Minimal Example

```cpp
#include "UILO.hpp"

using namespace uilo;

int main() {
    UILO app("Minimal");

    app.addPage({
        page({
            column(Modifier().align(Align::CENTER_X | Align::CENTER_Y), contains{
                button(
                    Modifier().setfixedWidth(200).setfixedHeight(80).setColor(sf::Color::Red)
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

    while (app.isRunning())
        app.update();
}
```

---

## Core Concepts

### Layout Is Everything

UI in UILO is structured through nesting **containers** (`row`, `column`) with optional **spacers** and **elements** (`button`, `text`, `slider`).

Every layout is built from:

* **Modifiers**: Size, alignment, color, interactivity.
* **Containers**: Rows, columns, and spacers to control positioning.
* **Elements**: Interactive or visual UI components.
* **Pages**: Top-level UI views.

---

## Detailed Examples

### Example: Basic Toolbar with Buttons

```cpp
auto toolbar = row(
    Modifier().setWidth(1.f).setfixedHeight(64).setColor(sf::Color(200, 200, 200)),
contains{
    spacer(Modifier().setfixedWidth(16).align(Align::LEFT)),

    button(
        Modifier().align(Align::LEFT | Align::CENTER_Y)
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
        Modifier().align(Align::RIGHT | Align::CENTER_Y)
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
});
```

### Example: Full UI Layout

```cpp
UILO ui("MULO", {{
    page({
        column(Modifier(), contains{
            // Toolbar
            toolbar,

            // Main Content
            row(Modifier().setWidth(1.f).setHeight(1.f), contains{
                // Sidebar
                column(
                    Modifier().align(Align::LEFT)
                        .setfixedWidth(256)
                        .setColor(sf::Color(155, 155, 155)),
                    contains{
                        // Sidebar contents here
                    }
                ),

                // Main Viewport
                row(
                    Modifier().setWidth(1.f).setHeight(1.f).setColor(sf::Color(100, 100, 100)),
                contains{
                    column(Modifier(), contains{
                        // Bottom Panel
                        row(
                            Modifier().setColor(sf::Color(120, 120, 120))
                                .setfixedHeight(96)
                                .align(Align::BOTTOM),
                        contains{
                            // Master Fader
                            row(
                                Modifier().align(Align::RIGHT)
                                    .setfixedWidth(150)
                                    .setColor(sf::Color(155, 155, 155)),
                            contains{
                                spacer(Modifier().setfixedWidth(16).align(Align::LEFT)),

                                text(
                                    Modifier().setColor(sf::Color(25, 25, 25))
                                        .setfixedWidth(0.5)
                                        .setHeight(0.25)
                                        .align(Align::CENTER_Y),
                                    "Master",
                                    "assets/fonts/OpenSans-Regular.ttf"
                                ),

                                slider(
                                    Modifier().setfixedWidth(16).setHeight(0.75)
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

            // Transport Bar
            row(
                Modifier().setWidth(1.f).setfixedHeight(256)
                    .setColor(sf::Color(200, 200, 200))
                    .align(Align::BOTTOM),
            contains{
                button(
                    Modifier().align(Align::CENTER_X | Align::CENTER_Y)
                        .setfixedWidth(256).setfixedHeight(128)
                        .setColor(sf::Color::Red),
                    ButtonStyle::Pill,
                    "KICK",
                    "assets/fonts/OpenSans-Regular.ttf",
                    sf::Color(230, 230, 230)
                ),
                spacer(Modifier().setfixedWidth(16).align(Align::CENTER_X)),
                button(
                    Modifier().align(Align::CENTER_X | Align::CENTER_Y)
                        .setfixedWidth(256).setfixedHeight(128)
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

## Modifiers

Modifiers control size, alignment, appearance, and interactivity.

### Size

* `setWidth(float percent)` – relative to parent (0.0 to 1.0).
* `setHeight(float percent)`
* `setfixedWidth(float pixels)` – absolute width.
* `setfixedHeight(float pixels)`

### Alignment

Use bitmask flags:

```cpp
align(Align::CENTER_X | Align::CENTER_Y);
```

### Colors

* `setColor(sf::Color)`
* Transparency respected (alpha channel affects rendering).

### Visibility

* `setVisible(bool)`

### Events

* `onClick([] { ... });` — click callback.

---

## Containers

| Container  | Description                         |
| ---------- | ----------------------------------- |
| `row()`    | Horizontal layout                   |
| `column()` | Vertical layout                     |
| `spacer()` | Empty space to push or pad elements |

### Example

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

* Clickable UI button.

```cpp
button(
    Modifier().setfixedWidth(128).setfixedHeight(64).setColor(sf::Color::Red),
    ButtonStyle::Pill,
    "Label",
    "assets/fonts/OpenSans-Regular.ttf",
    sf::Color::White
);
```

### Text

```cpp
text(
    Modifier().setHeight(0.1f),
    "Hello World",
    "assets/fonts/OpenSans-Regular.ttf"
);
```

### Slider

* Vertical slider (range 0–1).

```cpp
slider(
    Modifier().setfixedWidth(16).setHeight(0.75),
    sf::Color::White,
    sf::Color::Black,
    "slider_id"
);
```

---

## Pages

A `Page` holds a full UI layout.

```cpp
auto p = page({ column({...}) });
app.addPage({ p, "main" });
app.switchToPage("main");
```

---

## Event Handling

* All events are routed through UILO.
* Mouse clicks are automatically detected for elements with `onClick()`.
* Sliders automatically track drag input.

---

## Ownership Model

* You never `new` or `delete` an element manually.
* Elements are tracked globally by UILO’s internal ownership system.
* Clearing a page or shutting down cleans up everything automatically.

---

## Factory Functions

| Function   | Creates          |
| ---------- | ---------------- |
| `row()`    | Row container    |
| `column()` | Column container |
| `spacer()` | Spacer           |
| `button()` | Button           |
| `text()`   | Text label       |
| `slider()` | Slider           |
| `page()`   | Page             |

---

## Alignment Flags

| Flag              | Description         |
| ----------------- | ------------------- |
| `Align::LEFT`     | Left (default)      |
| `Align::CENTER_X` | Center horizontally |
| `Align::RIGHT`    | Right               |
| `Align::TOP`      | Top (default)       |
| `Align::CENTER_Y` | Center vertically   |
| `Align::BOTTOM`   | Bottom              |

Combine with `|` operator.

---

## License

UILO is licensed under the **Mozilla Public License 2.0 (MPL-2.0)**.

---