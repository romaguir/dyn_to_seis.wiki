###Welcome to the dyn_to_seis wiki
This module is for converting thermochemical mantle convection models to density and seismic velocity structure.  The conversion is based on thermodynamic calculations from PerPlex.  The PerPlex data is not part of the package.
To acquire the data necessary for the conversions, please email the author at romaguir@umich.edu (or use your 
own PerPlex data).  Conversion tables are available for EA Pyrolite, MORB, and harzburgite compositions, calculated using the elastic parameter database of Stixrude et. al. 2011, and using the attenuation model described in Maguire et al. 2016.

###Installation
to clone the git repository: git clone https://github.com/romaguir/dyn_to_seis

###Dependencies
This code is written in python2.7, and requires the following additional packages-  h5py, mayavi

###Example of velocity conversion of cylindrical Boussinesq models
Here we give an example in which we convert a thermochemical model of Brandenburg and van Keken (2007).  The temperature and composition fields are described in an input file named "TandC_half.dat", in which columns correspond to

x (km), y(km), theta (deg), depth (km), T (C), f (basalt fraction)

The Brandenburg and van Keken (2007) models are incompressible, and do not account for the increase in temperature with depth due to adiabatic compression.  The conversion from the potential temperatures of the Boussinesq models to absolute temperature depends on an adiabat, which we add to temperature field.  The adiabat we add is calculated for EA pyrolite, which a potential temperature of 1300 C.  The resultant T field must then be scaled to fit the conditions at the surface and core.

    from dyn_to_seis import dyn_to_seis
    m = dyn_to_seis.model_2d()
    m.read_2d(path_to_file='TandC_half.dat',fmt='pvk')
    m.add_adiabat('./adiabat_1573K.out',cmb_temp=3500')
    m.plot_TandC(type='scatter')

![](http://i.imgur.com/QT71PMF.png)

The velocity conversion can either be done assuming an equilibrium assemblage of pyrolite, or a mechanical mixture of basalt and harzburgite.  In the latter case, the velocity of the mixture is defined as V_mix = f*V_morb + (1-f)*V_harz, where f is the basalt fraction, V_morb is the velocity of basaltic component, and V_harz is the velocity of the harzburgite component.  Note, the basalt fraction given in the input file will be normalized such that 1.0 corresponds to pure basalt.  The velocity conversion is based on lookup tables defined in terms of P and T.  The P at each point in the model is determined from PREM.  An alternative approach to determining P is integrate the density model one layer at a time, although this seems to make little difference. 
 
     m.velocity_conversion(composition='mixture')

It is not straightforward to define the reference seismic profile of dynamic model.  A suitable reference might be the average velocity at each depth in the model, however in the half cylinder case this is biased by the choice of the particular section of the model.  In this example, the presence of the large slab sitting near the core mantle boundary biases the average velocities in the lower mantle to faster values.  There are two possible solutions.  One is simply to consider the the reference profile to be the average profile over the entire cylinder.  The second option is to average the values in a section of the model that doesn't contain any slabs or plumes.  The latter is the approach we take in this example. 
