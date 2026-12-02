# The Virtual Sports Bra

An interactive 3D museum of The Sports Bra (Portland, OR), inside and out. Drag to look around; tap a pink marker to open an exhibit.

Built for GEO 254 Drone Modeling II by Corey Williams.

## How it was made
- Room: iPhone LiDAR scan, merged with a separate jersey scan (aligned with point-cloud registration)
- Artifacts: individual photogrammetry scans, placed by hand in Blender
- Assembly: Blender → GLB
- Viewer: three.js (loaded from jsDelivr)

## Files
- `index.html`: the viewer, with exhibit labels in the `exhibit-data` block
- `thumbs/`: placard images
- `models/room.glb`: the room (iPhone LiDAR scan, with a higher-detail jersey scan merged in)
- `models/exterior.glb`: the storefront and sidewalk, aligned to the room's front wall
- `models/artifacts.glb`: individually scanned memorabilia placed in the room

To update the scan, export new GLBs from Blender and replace the files in `models/`. Objects whose names start with `Hanging_` are drawn double-sided.

Exhibit labels are drafts; confirm details with Sports Bra staff before sharing widely.
