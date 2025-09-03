import pyvista
import pypho
from pypho import graphics, target
pebble = pypho.target.get_pebble_dataset()
plotter = pyvista.Plotter()
plotter.add_mesh(pebble)
viewer = pypho.graphics.Viewer3D(plotter=plotter)
viewer.show(reset_plotter= True)
