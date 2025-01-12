## Why aren't my meshes following their Min LOD?

There's a good chance you haven't set `r.StaticMesh.MinLodQualityLevel`. This is explained at https://github.com/Jaskowicz1/LODOptimiser/wiki/Using-the-Tool#viewing-lods-per-quality-level

## Why is the details panel not showing the Min LODs per Quality levels are applying?

You may need to close the tab of the model and reopen it. Sometimes, it doesn't update (Mostly with Skeletal Meshes) and it just means you need to reopen the tab for that Mesh. If it still doesn't update, try closing the tab, applying again, and reopening the tab. If that still doesn't update, restart the editor and try again. If these steps don't work, report an issue using the Issues tab.