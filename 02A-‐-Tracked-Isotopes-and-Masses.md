# Fuel Isotopes and Mass Tracking
Within the VISION model, fuel and associated materials are tracked at varying levels of detail in order to appropriately capture the desired effects and impacts.  At the lowest level of detail, homogeneous products that do not undergo appreciable radioactive decay during the timespan of the simulation are treated as simple masses.  Examples of this include the mass of uranium ore (measured on a heavy-metal basis) and the mass of zirconium cladding that accompanies each unit of fuel mass.  For materials undergoing appreciable amounts of radioactive decay or which undergo chemical separations processes, masses are tracked on an isotopic basis utilizing any or all of the isotopes listed in the following section.  Where these materials are stored in longer-term buffers, such as wet storage or dry storage, there is an option to apply a decay matrix to forecast the transmuted masses at the time of discharge from the buffer.  **link the option; describe the calculation of the decay matrix**.  As VISION does not have the capability to compute transmutation within a reactor, the isotopics of fuel in the reactor are estimated by linear interpolation between the provided fresh and discharge reactor recipes.  The masses at each timestep of irradiation are tracked in increments of the timestep-batch size of the corresponding reactor.

## Available Isotopes and Categories
The following specific isotopes can be tracked within the VISION model.  It is not necessary to provide values for all of them if they are not needed for your analytical purposes.  

* He4
* Pb206 (stable)
* Pb207 (stable)
* Pb208 (stable)
* Pb210
* Bi209 (stable)
* Ra226
* Ra228
* Ac227
* Th228
* Th229
* Th230
* Th232
* Pa231
* U232
* U233
* U234
* U235
* U236
* U238
* Np237
* Pu238
* Pu239
* Pu240
* Pu241
* Pu242
* Pu244
* Am241
* Am242m
* Am243
* Cm242
* Cm243
* Cm244
* Cm245
* Cm246
* Cm247
* Cm248
* Cm250
* Bk249
* Cf249
* Cf250
* Cf251
* Cf252
* H3
* C14
* C-other
* Kr81
* Kr85
* Inert gas other (Kr, Xe)
* Rb
* Sr90 (include Y90 decay energy)
* Sr-other
* Zr93 (include Nb93m decay energy)
* Zr95 (include Nb95m decay energy)
* Zr-other
* Tc99
* Tc-other
* Ru106 (include Rh106 decay energy)
* Pd107
* Mo-Ru-Rh-Pd-other
* Se79
* Cd113m
* Sn126 (include Sb126m and Sb126 decay energy)
* Sb125 (include Te125m decay energy)
* TM-other (Be, Li, Co-Se, Nb, Ag-Te)
* I129
* Halogen-other (Br, I)
* Cs134
* Cs135
* Cs137 (include Ba137m decay energy)
* Cs-other
* Ba
* Ce144 (include Pr144m and Pr144 decay energy)
* Pm147
* Sm146
* Sm147
* Sm151
* Eu154
* Eu155
* Ho166m
* Lanthanide-other (including Y)


# Co-flows
These materials are tracked alongside the fuel materials listed above, and provide an additional capability for tracking non-fuel materials of interest.  Their use is optional.

* Fuel matrix zirconium
* Fuel matrix oxygen
* Fuel matrix C or SiC
* Fuel matrix other1
* Fuel matrix other2
* Fuel cladding zirconium
* Fuel cladding steel
* Fuel cladding C or SiC
* Fuel cladding other1
* Fuel cladding other2
* Hardware zirconium
* Hardware steel
* Hardware C or SiC
* Hardware other1
* Hardware other2
* Other 1
* Other 2
* Other 3
* Other 4
* Other 5

