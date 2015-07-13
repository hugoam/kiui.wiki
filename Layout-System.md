The center of kiui is its layout system.

The modern approach chosen for kiui is that everything must layout automatically from the start, without any work from the user. Position and size is no longer a property the user must specify. When the user needs to, though, it is still possible.

This involves two automatisms : sizing, and positioning of the widgets.

- Every widget in kiui is sized automatically : a text button will wrap around its text content, an image button around the image.
- Every widget in kiui layouts its children automatically : the widgets are laid out in sequence along the widget axis, and it is itself sized depending on its content.