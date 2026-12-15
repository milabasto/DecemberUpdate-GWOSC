# Built on Windows NotePad, Uploaded to GitHub
Gravitational Wave Time-Series Strain Visualization (using GWOSC Strain Data)


Overview
In this project, I attempted to visualize raw GWOSC strain data by wrestling file types and building my own visualizator in JavaScript. Strain data can be represented by a 1D array of numbers that represent the strain value h(t) at evenly spaced moments. This data combines strain from both arms by calculating the difference in changes of length and dividing by the resting length of the arm. 

GWOSC (Gravitational Wave Open Science Center) is the official public repository that contains open data from LIGO, Virgo, and KAGRA events. The actual GWOSC catalog of data that I used can be accessed here:
https://gwosc.org/eventapi/html/GWTC/ 

You can click on the event name in the catalog for more information. Each file is tagged with the corresponding interferometer. 
H1 - LIGO Hanford, L1 - LIGO Livingston, V1 - Virgo, K1 - KAGRA, G1 - GEO600, etc. 
H1 = Primary Interferometer (4 km) , H2 = Secondary Interferometer (2km) for LIGO Hanford, etc. 


Limitations
h(t) is heavily dominated by noise. Almost all of the numbers in raw strain data located in the file are noise from earthquakes, ocean waves, laser fluctuations, etc. As a result, different techniques and filters must be used to extract and isolate the gravitational wave chirp and both Prototype 1.0 and 2.0 graphs displayed contain noise. Strain data also includes a list of consecutive amplitudes where each sample advanced by a fixed timestep based on the sampling rate. 

LIGO samples data at either 4,096 Hz or 16,384 Hz (2^12 or 2^14 measurements every second) as powers of two are more computationally efficient and cover the entire sensitivity range for most black hole mergers. The code written for the CSV sample works only on 4,096 Hz due to browser limitations as 16,384 Hz led to constant crashes. Prototype Version 2.0 (as of Nov 2026)  contains no filtering or noise reduction so currently the graph displays noise. Typically, features like bandpass filtering, whitening, and others are utilized to visualize the actual chirp from a passing gravitational wave. 

GWOSC uses both HDF5 (Hierarchical Data Format) and GWF (Gravitational Wave Frame). HDF format can be quite common for large datasets while GWF is used by real researchers working in this field. I used a file converter into CSV which is a better format in a Google Site but is worse for rendering large amounts of data. I tried messing around with excessive file splitting and downsampling before deciding on which file to upload to this Google Site CSV. 




Technical Specs
Programming Languages: HTML5, CSS3, JavaScript

Numerical Computing: Decimal.js

Visualization Library/Interactive Controls: Chart.js		Zoom: Hammer.js

Data Format: CSV	with data extracted from Gravitational Wave Open Science Center (GWOSC)  							4096 Hz  

Visualization Library/Interactive Controls: Chart.js		Zoom: Hammer.js

Data Format: CSV	with data extracted from Gravitational Wave Open Science Center (GWOSC)  							4096 Hz  
