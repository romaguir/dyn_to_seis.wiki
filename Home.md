### Welcome to the dyn_to_seis wiki
This module is for converting thermochemical mantle convection models to density and seismic velocity structure.  The conversion is based on thermodynamic calculations from PerPlex.  The PerPlex data is not part of the package.
To acquire the data necessary for the conversions, please email the author at romaguir@umich.edu (or use your 
own PerPlex data).  Conversion tables are available for EA Pyrolite, MORB, and harzburgite compositions, calculated using the elastic parameter database of Stixrude et. al. 2011, and using the attenuation model described in Maguire et al. 2016.

### Installation
to clone the git repository: git clone https://github.com/romaguir/dyn_to_seis

If the cloned repository is in your $PYTHONPATH, the no further steps ought to be necessary, besides installing the dependencies listed below (if you don't already have them).

### Dependencies
This code is written in python2.7. If you are using the anaconda installation, the only additional packages required are seis_tools, h5py and mayavi. The latter two can be installed via 'conda install', and seis_tools can be downloaded with git clone https://github.com/romaguir/seis_tools.

### Example of velocity conversion of cylindrical Boussinesq models
Here we give an example in which we convert a thermochemical model of Brandenburg and van Keken (2007).  The temperature and composition fields are described in an input file named "TandC_half.dat", in which columns correspond to

x (km), y(km), theta (deg), depth (km), T (C), f (basalt fraction)

The Brandenburg and van Keken (2007) models are incompressible, and do not account for the increase in temperature with depth due to adiabatic compression.  The conversion from the potential temperatures of the Boussinesq models to absolute temperature depends on an adiabat, which we add to temperature field.  The adiabat we add is calculated for EA pyrolite, which a potential temperature of 1300 C.  The resultant T field must then be scaled to fit the conditions at the surface and core.  The following code illustrates how to read and plot an input model.

    from dyn_to_seis import dyn_to_seis
    m = dyn_to_seis.model_2d()
    m.read_2d(path_to_file='TandC_half.dat',fmt='pvk')
    m.add_adiabat('./adiabat_1573K.out',surface_temp=273,cmb_temp=3500')
    m.plot_TandC(type='scatter')

![](http://i.imgur.com/QT71PMF.png)

The velocity conversion can either be done assuming an equilibrium assemblage of pyrolite, or a mechanical mixture of basalt and harzburgite.  In the latter case, the velocity of the mixture is defined as V_mix = f*V_morb + (1-f)*V_harz, where f is the basalt fraction, V_morb is the velocity of basaltic component, and V_harz is the velocity of the harzburgite component.  Note, the basalt fraction given in the input file will be normalized such that 1.0 corresponds to pure basalt.  The velocity conversion is based on lookup tables defined in terms of P and T.  The P at each point in the model is determined from PREM.  An alternative approach to determining P is integrate the density model one layer at a time, although this seems to make little difference. 


It is not straightforward to define the reference seismic profile of dynamic model.  Here we use the average velocity at each depth in the model.  However, this may not be ideal since in this example the presence of the large slab sitting near the core mantle boundary biases the average velocities in the lower mantle to faster values.  It may be better to consider the the reference profile to be the average profile over the entire cylinder, or to consider the reference to be the velocities calculated along an adiabat corresponding to the average potential temperature of the model.  To perform the velocity conversion (and plot the output), we can do
 
     m.velocity_conversion(composition='mixture')
     m.plot_field('dvp')
![](http://i.imgur.com/RDNKMTS.png)

To write the output of the velocity conversion to a file

    m.write_2d_output(filename='TandC_half_converted.dat')

The columns in the output file correspond to 

 x (km), y(km), theta (deg), depth (km), T (C), f (basalt fraction), dvp (%), dvs (%), drho (%)

Note, the T field in the output is absolute T, and not potential T.

### S40RTS filter example
To determine how a geodynamic model might be imaged seismically, we can convolve the hypothetical seismic velocity structure with a tomographic resolution operator. The following example shows how we can write input files which can be convolved with the S40RTS (Ritsema et al. 2011) resolution operator.  As in the previous example, we will start by first reading in a half cylinder model from Brandenburg and van Keken (2007).

    from dyn_to_seis import dyn_to_seis
    m = dyn_to_seis.model_2d()
    m.read_2d(path_to_file='TandC_half.dat',fmt='pvk')
    m.add_adiabat('./adiabat_1573K.out',cmb_temp=3500')
    m.velocity_conversion(composition='mixture')

Next we need to project the velocity perturbations of the half cylinder model into 3D, by rotating about the symmetry axis.  We will do this with the model_2D method 'twoD_to_threeD', which returns a 3D model (i.e., an instance of the model_3d class).  We must specify the number of points in radius, longitude, and latitude of the 3D model.

    mod3d = m.twoD_to_threeD(npts_z=51,npts_lat=181,npts_lon=361,var='dvs')

We can also plot the 3D model.  If the step size used in the 3D model is very small, the plotting will take a long time.  It's best to only use the 3D plotting with large step sizes, as a test that the model is correctly being mapped to 3D.

    mod3d.plot_3d()

![](http://i.imgur.com/5Q8laRz.png)

Since we are rotating a half cylinder model about an axis, structures located away from the axis will be mapped into rings.  Only structures near the poles will be projected into 3D in a meaningful way.
Therefore, we should pic 'target' structures to image, and rotate them to one of the poles in the half cylinder model before the projection to 3D.  In this case, the plume pile at theta=0 in the half cylinder is the structure we wish to image.  Be default theta=0 in the half cylinder is mapped to the north pole in the 3D model.  If we wish to test how a structure would be imaged somewhere else, we need to perform a solid body rotation of the mantle, with respect to the surface.  This can be done simply with the 'rotate_3d' method of the model3d class.
The rotate_3d method rotates the north pole of the model to a desired latitude and longitude.  For example,
to rotate the plume pile to Michigan, we can do:

    mod3d.rotate_3d(destination=(45,-84))
    mod3d.plot_3d()

![](http://i.imgur.com/0TKrQOU.png)

To write input files for the S40RTS filter

     from seis_tools.models.models_3d import write_s40_filter_inputs
     write_s40_filter_inputs(mod3d,save_dir='geodynamic_filtering',model_name='brandenburg08')

This will generate npts_z - 1 files, each of which corresponds to the velocity anomaly within a depth layer.  The tomographic filtering software is not available as part of this package.