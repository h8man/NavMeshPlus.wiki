### NAVMESH PLUS

###### by h8man

## INTRO
This short tutorial will show you how to utilize most basic scenarios with NavMeshPlus.
To begin with, lanch Unity and crate new project from 2D Template. Add Tilemap to the scene, add three of them and call Ground, Walls and Pond. Import sprites that will be used as palette. For example 3 solid colored sprites. Create new palette and drag your imported sprites

 [[images/Intro-01.png]]

Paint your ground in any mean. For example by solid "green" brush. Change "Active Tile Map" in palette to "Walls", paint some obstacles, than select "Pond" and draw body of water.

 [[images/Intro-02.png]]

## NAV MESH PLUS
Download NavMeshPlus and copy NavMeshComponents into your asset folder. Now add EmptyObject in the root, rotate (-90;0;0), call it "NavMesh", add NavMeshSurface2d component to it. Open grid, select "Walls", add NavMeshModifier component. Select "NavMesh", in inspector hit "Bake".

 [[images/NavMesh-01.png]]

 [[images/NavMesh-02.png]]

As you see all area is walkable. Lets override it, in NavMeshModifier component  select Override Area - Not Walkable and hit bake. Areas will be carved out

 [[images/NavMesh-03.png]]

Now add NavMeshModifier Component to "Pond" Tilemap, override area with your area type, and bake again. Now pound is also carved out form mesh.

 [[images/NavMesh-04.png]]

Add NavMeshAgents and details, be aware that agent tend to rotate game object, that can be undesirable, so you should fix its rotation:
```C#
	void Start()	{
		var agent = GetComponent<NavMeshAgent>();
		agent.updateRotation = false;
		agent.updateUpAxis = false;
	}
```
Add this on Start for every of agents, and you ready to chase with obstacle avoidance

 [[images/NavMesh-05.png]]

## OTHER GRIDS
Some games want to use hexagonal or isometric grid, or even diamond grid. NamMeshPlus can be done in other types of grid as well. But only if spites has a shape of a grid.

 [[images/Grid-01.png]]

But in some cases sprite can be differ from grid and we want clean navigation though tile. To do that we override all tiles with a grid. First we need to have a mesh that has a form of a tile. Import mesh for hexagon tile (use blender or any other 3D software):

 [[images/Grid-02.png]]

Add your hexagon to the scene and rotate it to face, and scale down to cell size:

 [[images/Grid-03.png]]

Check "Override By Grid" and all tiles will have a shape of used prefab. Even if this option disabled, all sprites wihtout proper mesh will be substituted with used one. 

 [[images/Grid-04.png]]

If we remove prefab and leave override option, all tiles will be considered as squares
 [[images/Grid-05.png]]

## BAKING MAZE
Other common task is not to carveout obstacles, but to navigate trough maze, where we can folow only strict path. To do that Bake with Default Area - Not Walkable, and NamMeshModifier - Walkable, and you will get this:

 [[images/Maze-01.png]]

Any sprite in the Grid object with NavMeshMdifier will be added into bake process (sprite sgould have mesh). You can build bridges or baricades. Those object added into NavMesh as static data.

 [[images/Maze-02.png]]

Enjoy "fully featured" 2D run and chase game "RedHotSweetPeper"

 [[images/End-01.png]]

## THE END
References:
1. NavMeshSurface - https://docs.unity3d.com/Manual/class-NavMeshSurface.html
2. NavMeshSurface2d - https://github.com/h8man/NavMeshPlus
3. The Game Demo - https://github.com/h8man/RedHotSweetPepper
4. Forum to discuss - https://forum.unity.com/threads/2d-navmesh-pathfinding.503596/
