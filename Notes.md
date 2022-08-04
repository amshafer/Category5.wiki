
## Wayland TODO
- [ ] position of hint popups is too high. It should be under the cursor in firefox
  - [ ] this is probably from not honoring the "xdg_popup.set_anchor" and set_gravity field?
- [ ] resize on corner drag is broken? Retest
- [ ] handle wl_pointer.set_cursor
- [ ] keyboard focus/feedback in chrome search bar
- [ ] copy/paste support (wanted by chrome)
- [ ] still more use-after-releases happening when watching reddit videos on firefox
  - [ ] (related?) crash on chromium when opening settings after this
    - [ ] 'vulkan_compositor' panicked at 'assertion failed: self.wm_apps.id_exists(id.into())'

## Scrolling support:
- [ ] opt into dynamic viewports and scissors
- [x] Make a thundr Viewport object
  - [ ] Need to make a uniform buffer per viewport
  - [ ] has an offset all 
- [ ] Make a "drawing batch" abstraction in thundr
  - [ ] has a surfacelist + a viewport
- [ ] Add "viewport" layoutnode type to distinguish a viewport boundary.
  - [ ] this holds the batch object from above, new surface list boundary
- [ ] create_thundr_surf_for_el will add to the parent viewport

## Dakota TODO
- [ ] perf issues in text example on linux?

## Perf ideas
- [ ] Save mappings to common things like window list resources
- [ ] Eliminate cbuf re-recording when possible
- [ ] While minting ECS ids track them in integer bitmaps to allow searching 32 entries
  at once, then find the bit inside that int to know which index is free
- [ ] Store LayoutNodes and Thundr Surfaces in property maps, each Element is given
  a property to look them up with.