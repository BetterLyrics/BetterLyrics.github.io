# Album Art

Customize the behavior, appearance, and animations of the album cover and song info displayed within the lyrics window.

## Album Art Area Style
- <AppIcon name="Circle" /> **Corner Radius**: Adjust the corner rounding of the album cover image (from 0% for a sharp square, up to 100% for a perfect circle).
- <AppIcon name="SquareShadow" /> **Shadow Diffusion**: Increase or decrease the size and intensity of the drop shadow rendered behind the album cover (0-64).

## Album Art Effect
- <AppIcon name="SlideTransition" /> **Album Art Switch Animation**: Choose the transition animation when a song changes and a new album cover loads:
  - **Crossfade**: The old cover smoothly blends into the new cover.
  - **Slide**: The new cover slides in over the old one.
- <AppIcon name="PanelRightContract" /> **Fade Out**: Applies a directional transparency gradient to the album cover. You can precisely configure the **Start Point** (X,Y) and **End Point** (X,Y) coordinates (0-1) to control the direction and intensity of the fade.
- <AppIcon name="CubeRotate" /> **Parallax Tilt**: Enables a 3D interactive effect where the album cover dynamically tilts in response to your mouse cursor hovering over it.

## Song Info Effect
- <AppIcon name="SquareShadow" /> **Song Info Shadow**: Increase or decrease the drop shadow rendered behind the song title and artist text (0-64).
- <AppIcon name="ArrowLeft" /> **Auto-scroll Song Info**: Enables a scrolling marquee animation for the song title and artist text when it is too long, regardless of mouse hover. This ensures that very long track names that exceed the available width are completely readable.
