# Get started
We have 
* created a new usecase,
* added a new model profile in it, 
* tried creating geometry model and meshing them, 
* edit the model profile,
in the README. 

If you skip that part, it is recommended to have a look on that part. The next part would be introducing other functions which enable you to manage your parametric models better.

## Download
Back to the example, we have 3 tasks now:
```
Task:
        task_id    stp     h5    msh model_name   stl   xdmf    vtk
0  230811143644  False   True  False     p_wall  True   True  False
1  230811143859  False  False  False     p_wall  True  False  False
2  230811143945  False  False  False     p_wall  True  False  False
```
Normally the workflow downloads them after a task completes, but there are scenarios when you deleted them in the /output and you would like to use them again. In this case we can download them by **-dl**. It has several options for you:
|Command|Description|
|---|---|
|[task_id]|Download one task specified by the task id|
|[datetime] [datetime]|Download tasks created within given time range.|
|all|Download all tasks in this usecase.|

All task ids are constituted by year-month-hour-minute-second, which is by design to convenient locating them. Let's say that we want tasks 0 and 1, in my case the time range is 2308111436 to 2308111439:
```python
python am4.py -dl 2308111436 2308111439
```
Then you would probably get the similar return:
```
Task 230811143644 Downloaded successfully.
no mesh file in task 230811143859 found, skip...
Task 230811143859 Downloaded successfully.
```

## Import file

Amworkflow also supports processing imported geometry file (.stl, .stp) or creating parametric models based on a geometry file. Let's firstly try importing a file. You may find *map.stl* in /examples/models:
```
python am4.py -n p_wall -impt <path/to/model>
```
The return would be:
> Done. Quitting...
Then we get the info:
```python
python am4.py
```
The info of model p_wall has changed:
```
Model Profile:
  model_name        created_date                  imported_file_id
0     p_wall 2023-08-11 14:36:43  cd5f03b0837204eab5cc3ebc9c388fdf

Imported Files:
  filename                            md5_id
0  map.stl  cd5f03b0837204eab5cc3ebc9c388fdf
```
This tells you that model has been imported and p_wall will include this model in your parametric design. When you construct your model in *geometry_spawn(pm)*, an parameter containing the imported model is already defined as **pm.imported_model**. Therefore, if your model needs files imported, please not use parameter name "imported_model". If your parametric model is already prepared, it is also OK to directly run
```bash
python bar.py -n foo -gp x x x x -gpv x x x x ..... impt path/to/your/import/model 
```
The workflow will also compute the md5 of imported file so if you try importing the same file twice, amworkflow will keep using the one in db already.

### Change import file
What if you want to import another file in p_wall? 
The flag for this function is **-rp**. In this example, we replace the import file with /sample/models/terrain.stl.
```
python am4.py -n p_wall -rp <path/to/model>
```
Then we get the model info:
```
python am4.py
```
```
Model Profile:
  model_name        created_date                  imported_file_id
0     p_wall 2023-08-11 14:36:43  f62dce09678505495db93837e3e03029

Imported Files:
      filename                            md5_id
0      map.stl  cd5f03b0837204eab5cc3ebc9c388fdf
1  terrain.stl  f62dce09678505495db93837e3e03029
```
As is shown that terrain.stl has been imported and is currently the imported_file of p_wall.

### Processing imported file
Let's try adding a basement for terrain.stl. First move to usecase folder if you are still in /test_am4:
```bash
cd ..
```
we create a new folder add_base and move into it, then create a new py script adb.py:
```bash
mkdir add_base && cd add_base
touch adb.py
```
Then, input the code for adding a base:
```python
from amworkflow.src.interface.api import amWorkflow as aw
@aw.engine.amworkflow()
def geometry_spawn(pm):
    imp = pm.imported_model
    bbox = aw.geom.get_occ_bounding_box(imp)
    edge = aw.geom.topo_explorer(imp, "edge")
    xx = []
    yy = []
    #select all edges on the boundary.
    for e in edge:
        xmin, ymin, zmin, xmax, ymax, zmax = aw.geom.get_occ_bounding_box(e)
        if (ymin + ymax < 1e-3) or (abs((ymin + ymax)*0.5 - bbox[4]) < 1e-3):
            xx.append(e)
        if (xmin + xmax < 1e-3) or (abs((xmin + xmax)*0.5 - bbox[3]) < 1e-3):
            yy.append(e)
    edges = xx + yy
    #build a compound of all edges
    wire = aw.geom.geometry_builder(edges)
    #get the zmax of the new wire object for creating the basement.
    wire_zmax = aw.geom.get_occ_bounding_box(wire)[-1]
    prism = aw.geom.reverse(aw.geom.create_prism(wire,[0,0,-wire_zmax], True))
    #get the bounding box of the import model
    xmin, ymin, zmin, xmax, ymax, zmax = aw.geom.get_occ_bounding_box(imp)
    pts = [aw.geom.pnt(xmin, ymin, 0),
            aw.geom.pnt(xmax, ymin, 0),
            aw.geom.pnt(xmax, ymax, 0),
            aw.geom.pnt(xmin, ymax, 0)]
    #create the bottom of the basement
    btm_wire = aw.geom.create_wire_by_points(pts)
    btm_face = aw.geom.reverse(aw.geom.create_face(btm_wire))
    #create a cutter for trimming the prism.
    cutter = aw.geom.create_prism(aw.geom.scale(btm_face, aw.geom.get_face_center_of_mass(btm_face,True),1.2),[0,0,-15],True)
    prism = aw.geom.reverse(aw.geom.cutter3D(prism, cutter))
    #sew the prism, the bottom face and the imported model together
    output = aw.geom.geometry_builder([prism, btm_face, imp])
    return output
```
Let's first skip the part of how the codes here work. You will find documentations regarding them in other page.
Now we are free to go:
```bash
python adb.py -n add_base -impt </your/dir/path/>examples/models/terrain.stl
```
You would get the return if successful:
```
no mesh file in task 230811165245 found, skip...
Task 230811165245 Downloaded successfully.
```
Previously the terrain looked like this:

![terrain](https://github.com/BAMresearch/amworkflow/assets/102924717/c73cfc81-2a2d-4798-9a7d-285922ff644f)

Now the output looks like this:

![terrain_with_base](https://github.com/BAMresearch/amworkflow/assets/102924717/f481280c-17a8-4fba-b5e8-5975ea77fac1)
