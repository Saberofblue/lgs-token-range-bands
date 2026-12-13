## Foundry VTT 13/14 build (v2.0.0)

This build (github.com/Saberofblue/lgs-token-range-bands) runs on Foundry 13 and 14. Range bands are drawn on the canvas and shared with every client on the scene (Foundry 14 removed the measured templates the original used), and the narrative labels apply to both the drag ruler and the token ruler introduced in Foundry 13. Configuration, the Token HUD button and the Scene Configuration fields work as before. Requires libWrapper.

# Lyinggods Token Range Bands and Narrative Drag Ruler

This modules creates range bands and modifies the drag ruler to support abstracted range bands such as far, close, medium, etc instead of dealing with fiddly feet or meters.

## Token Range Bands

Creates range bands around the selected token using the token HUD. 

### Activating Range Bands

<img src="https://github.com/Lyinggod/lgs-token-range-bands/blob/main/images/show%20range%20bands.gif" width=500>

**Update:** Moving the token automatically removes the range bands.

### Configuring Range Bands

Range Bands are configured in _Configure Settings_.

<img src="https://github.com/Lyinggod/lgs-token-range-bands/blob/main/images/show%20config.png" width=400>

Range bands are defined in the _Distance Configuration_ dialog. 

<img src="https://github.com/Lyinggod/lgs-token-range-bands/blob/main/images/show%20range%20config.png" width=400>

The names are used to define text shown for the narrative drag ruler (see below) and the _Relative Range Distance_ is the relative distance between between the bands. These distances are also used by the drag ruler.

_Drag Rule Approximation_ applies to scenes with grid type _Square_. By default, Foundry appears to use Euclidean calculations when cacluating the drag ruler distance. This means that diagonal measurements are not the same straight line distance as straight up, down, left, or right measurements. This setting attempts to remove this desparity. The result is that diagonal measurements will not match to the number of square. The feature has limited use as diagnol measuremeants are now use absolute distance and are not done by counting squares and using the center of square as the "snap=to" point.

<img src="https://github.com/Lyinggod/lgs-token-range-bands/blob/main/images/short%20range%20example.png" width=400>

<img src="https://github.com/Lyinggod/lgs-token-range-bands/blob/main/images/short%20range%20diagonal%20example.png" width=400>

### Scene Configuration

<img src="https://github.com/Lyinggod/lgs-token-range-bands/blob/main/images/scene%20configure%20example.png" width=400>

The _Range Band Multiplier_ is used to change the size of the range bands on a per scene basis depending on the scale of the map. It may need to be adjusted for each map.

### Narrative Drag Ruler

The drag ruler can show a narrative value such as "Short", "Close", "Not Far", "Really Far", etc instead of a numeric distance.

You can set the scene so that only narrative measurements are used, only numeric measurements are used, or both are used.

If the drag ruler exceeds the last range the the distance is marked as _Range Exceeded_. 

<img src="https://github.com/Lyinggod/lgs-token-range-bands/blob/main/images/drag%20bar%20example.gif" width=500>

## Credits
The range band code is based on the code by _Leogar_ on the Foundry Vtt Discord Server.

The narrative range bands were inspired by module _Roger's Additional Metric Ruler Labels_ by Roger92.



## Rutz's Tactics View

With [Rutz's Tactics View](https://www.patreon.com/Rutz179) (module `rutz-diorama`, tested with 3.0.0) active, range bands shown for a token are also drawn over the 3D view, lying on the ground around the token and following the camera. The view's panel gains a Range Bands button (two circles) that toggles the bands of the selected tokens, the same as the Token HUD button.
