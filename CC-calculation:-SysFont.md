# CC calculation SysFont

## Function

```python
def SysFont(name, size, bold=False, italic=False, constructor=None):
    """pygame.font.SysFont(name, size, bold=False, italic=False, constructor=None) -> Font
       create a pygame Font from system font resources

       This will search the system fonts for the given font
       name. You can also enable bold or italic styles, and
       the appropriate system font will be selected if available.

       This will always return a valid Font object, and will
       fallback on the builtin pygame font if the given font
       is not found.

       Name can also be a comma separated list of names, in
       which case set of names will be searched in order. Pygame
       uses a small set of common font aliases, if the specific
       font you ask for is not available, a reasonable alternative
       may be used.

       if optional contructor is provided, it must be a function with
       signature constructor(fontpath, size, bold, italic) which returns
       a Font instance. If None, a pygame.font.Font object is created.
    """
    if constructor is None:
        constructor = font_constructor

    if not Sysfonts:
        initsysfonts()

    gotbold = gotitalic = False
    fontname = None
    if name:
        allnames = name
        for name in allnames.split(','):
            name = _simplename(name)
            styles = Sysfonts.get(name)
            if not styles:
                styles = Sysalias.get(name)
            if styles:
                plainname = styles.get((False, False))
                fontname = styles.get((bold, italic))
                if not fontname and not plainname:
                    # Neither requested style, nor plain font exists, so
                    # return a font with the name requested, but an
                    # arbitrary style.
                    (style, fontname) = list(styles.items())[0]
                    # Attempt to style it as requested. This can't
                    # unbold or unitalicize anything, but it can
                    # fake bold and/or fake italicize.
                    if bold and style[0]:
                        gotbold = True
                    if italic and style[1]:
                        gotitalic = True
                elif not fontname:
                    fontname = plainname
                elif plainname != fontname:
                    gotbold = bold
                    gotitalic = italic
            if fontname:
                break

    set_bold = set_italic = False
    if bold and not gotbold:
        set_bold = True
    if italic and not gotitalic:
        set_italic = True

    return constructor(fontname, size, set_bold, set_italic)
```

## Control flow graph

```python
def SysFont(name, size, bold=False, italic=False, constructor=None):
    #1
    if constructor is None:
        #3
        constructor = font_constructor
    #2
    if not Sysfonts:
        #5
        initsysfonts()
    #4
    gotbold = gotitalic = False
    fontname = None
    if name:
        #7
        allnames = name
        for name in allnames.split(','):
            #9
            name = _simplename(name)
            styles = Sysfonts.get(name)
            if not styles:
                #11
                styles = Sysalias.get(name)
            #10
            if styles:
                #13
                plainname = styles.get((False, False))
                fontname = styles.get((bold, italic))
                if not fontname and not plainname:
                    #15
                    (style, fontname) = list(styles.items())[0]
                    if bold and style[0]:
                        #19
                        gotbold = True
                    #18
                    if italic and style[1]:
                        #21
                        gotitalic = True
                    #20
                elif not fontname:
                    #16
                    fontname = plainname
                elif plainname != fontname:
                    #17
                    gotbold = bold
                    gotitalic = italic
                #14
            #12
            if fontname:
                #23
                break
            #22
        #8
    #6
    set_bold = set_italic = False
    if bold and not gotbold:
        #25
        set_bold = True
    #24
    if italic and not gotitalic:
        #27
        set_italic = True
    #26
    return constructor(fontname, size, set_bold, set_italic)
```
[[https://i.imgur.com/5yWYtQD.png]]

## Calculation

- Edges = 41
- Nodes = 27
- Connected components = 1  
41 - 27 + 2*1 = 16

#### CC from hand calculation = 16

#### CC from Lizard = 20