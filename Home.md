Ren'Py is a free visual novel engine which is easy and fun. A casual creator can get away with using the basic Ren'Py language to create a good story without any programming know-how. But if you want to do more, that will require a little more effort.

This is a project to document the best ways to implement in Ren'Py some of the most common elements in Visual Novels.

Images
Backgrounds
How To: Transition to another background

Characters  
How To: Show & Hide  

    show mayuri 
  
How To: Position

(X, Y, Z)

X position

    # Show a character aligned to bottom-center of screen.
    show mayuri
    show mayuri at default # use this instead if an image with the same tag is shown on-screen.

    # Show a character aligned to bottom-left of screen & bottom-right of screen respectively.
    show mayuri at left
    show mayuri at right

    # Show a character standing at an exact spot.
    # In this example, the character is centered at 0.75.
    show mayuri:
        xcenter 0.75

    # Show a character standing in a general area within the screen's bounds.
    # In this example, the character will stand a little to the right.
    show mayuri:
        xalign 0.6

Y position 

To lower a character, use the `yanchor` transform property.  
Set `yanchor` to a value from 0.0 to 1.0, where 1.0 is the default and 0.0 is fully lowered off-screen.   
For example: To lower a character 75% of the way, you would set `yanchor` to 0.25  
Note: If `yanchor` is greater than 1.0, the character will hover over the bottom. Unless your character has a full body, you almost never want to do that.
    
    # Lower a character halfway
    show mayuri:
        yanchor 0.5

    # Lower a character completely
    show mayuri:
        yanchor 0.0

To position the character along the X-axis, you can either use a default transform or a custom transform.

The default transforms are left, 

To position your character, you can use the basic method below - and if that doesn't work, you can use the advanced method.

Basic: use the [default transforms](https://www.renpy.org/doc/html/transforms.html?highlight=truecenter#default-transforms).

    +-----------------------------------------------------------+
    |topleft, reset               top                   topright|
    |                                                           |
    |                                                           |
    |                                                           |
    |                                                           |
    |                          truecenter                       |
    |                                                           |
    |                                                           |
    |                                                           |
    |                                                           |
    |left                   center, default                right|
    +-----------------------------------------------------------+
  
How To: Move (animated)
How To: Resize
How To: Zoom (animated)
How To: Animate
How To: Lip flap

# Screens
How To: Change the Dialogue Box Style
If you want to use a custom image for the dialogue box, place it at "gui/textbox.png".
