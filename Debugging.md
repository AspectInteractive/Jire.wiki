# Debugging

The code that is checked when using the chat commands /render-geometry or /terrain-geometry can be found in DebugVisualizations.cs and DebugVisualizationCommands.cs. These boolean values (e.g. RenderGeometry) are checked by WorldRenderer.cs, which ultimately renders the debug geometry via the code in fig 1 within the DrawAnnotations() function. This function uses the RenderDebugGeometry() function from the SpriteRenderables.cs class (see fig 2) for the /render-geometry command. Other debug geometry classes are also rendered via an overload of this RenderDebugGeometry() function.

fig 1:
`for (var i = 0; i < preparedRenderables.Count; i++)`
    `preparedRenderables[i].RenderDebugGeometry(this);`

fig 2:
`Game.Renderer.RgbaColorRenderer.DrawRect(tl, br, 1, Color.Red);`