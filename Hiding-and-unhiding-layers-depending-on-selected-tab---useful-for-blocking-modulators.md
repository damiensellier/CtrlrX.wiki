If you want to set some modulators to be read only, so the user can't interact with them there are a few things that you can do.
With uiLabels, you can turn off uiLabelEditOnSingleClick and uiLabelEditOnDoubleClick

With some modulators (notably uiToggleButton) this is not possible so you can create a new layer above the modulators (in this case called Mask Layer) and place a Custom Component over the modulators you want to disable.  Make it transparent and turn off the title.

In my case I only needed it present on 1 of 3 tabs of a uiTabs.  This is the code I used to do that, triggered with uiTabsCurrentTabChanged.  Note the first tab has tabIndex == 0

This code shows how to read the tab index, and also how to hide and show layers.  Note that layers are part of the Canvas, so getCanvas is required.

```
toolSelectTabChange = function(--[[ CtrlrModulator --]] mod, --[[ number --]] tabIndex)
if tabIndex == 1 then
    layer = panel:getCanvas():getLayerByName("Mask Layer"):setVisible (true)
else
    layer = panel:getCanvas():getLayerByName("Mask Layer"):setVisible (false)
end --if
end
```