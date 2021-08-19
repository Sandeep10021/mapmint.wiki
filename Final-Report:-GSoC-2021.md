# **Integrating 3D scene builder as WPS services within MapMint administration User Interface**

## **Google Summer of Code 2021**
* Author - [Sandeep Saurav](https://wiki.osgeo.org/wiki/User:SandeepSaurav)
* Mentor 1 - [Gérald Fenoy](https://wiki.osgeo.org/wiki/User:Djay)
* Mentor 2 - [Rajat Shinde](https://wiki.osgeo.org/wiki/User:RajatShinde)
* Organization - [OSGeo](https://www.osgeo.org/)
* Developer Community - [MapMint](http://www.mapmint.com/), [ZOO-Project](http://www.zoo-project.org/)

### **Abstract**
MapMint is a geographic information system (GIS) software on the Internet designed to facilitate the deployment of spatial data infrastructures (SDI). MapMint is for individuals and organizations wishing to manage and optimize SDI establishment and deployment of dynamic mapping applications. The application centralizes and simplifies a number of GIS and WebGIS functionality. The different levels of user rights divide tasks according to the public (system administrators, GIS specialists, GIS technicians, cartographers, webmasters etc). The SDI comprises users, tools (MapMint web software and MapMint4ME Android app) and the data (currently, images and location ) recorded by the users. MapMint4ME  is an Android app for MapMint web-service which is built on top of the ZOO-Project. The ZOO-Project is an SDI manager which gives the users the capability of building their own map and web applications using Mapserver as the   Open Geospatial Consortium (OGC) services engine. MapMint allows multiple tasks relating to the implementation of an SDI from a modular and user-friendly administration interface.

**The user can use MapMint, according to his rights:**
> * Import and store vector and raster GIS data
> * Query database server and WMS / WFS external
> * Publish geographic data in the form of WMS, WFS and WMTS
> * Treat, edit and Data Sources style
> * Compose and save maps in the form of projects (map files)
> * Configure and generate mapping applications
> * Configure and run a cartographic portal
> * Visualize and share maps

MapMint includes several free software in a complete and coherent web mapping platform, whose operation is based on the use of open standards geomatics and the internet. At the heart of MapMint we have the ZOO-Project, an application to simply and efficiently deploy [WPS](https://www.ogc.org/standards/wcs) (Web Processing Service) data processing. A set of web services is available MapMint, from simple display of a web page in the application to complex geographical treatments. Other types of web services are implemented, including visualization and querying spatial data, [WMS](https://www.ogc.org/standards/wms) (Web Map Service). Access to geographic data in vector format is via the [WFS](https://www.ogc.org/standards/wfs) (Web Feature Service) or access to image data via [WCS](https://www.ogc.org/standards/wcs) (Web Coverage Service). All these web services are provided by MapServer. The various files necessary for the functioning of MapServer and dynamic mapping applications are managed by MapMint services which provide a friendly interface for interacting with these web services. ZOO-Project and MapServer applications based on an Apache web server to access the application via HTTP and HTTPS communication protocols. In the Windows environment, IIS can be used instead of Apache.

<p align="center"><img src="http://mapmint.github.io/userguide-fr/en/images/mapmint-arch.png" width="700" height="433"></p>
<p align="center" ><font size="7"><b>Overview of Mapmint Architecture</b></font></p>

### **Motivation**
The aim of the project is to Integrate 3D scene builder as WPS services within MapMint administration User Interface. At present the user can only visualize the 2D maps and can even generate one of them. So, my major motivation for this project is to create an user interface as WPS service within MapMint such that the user cannot only visualize the 3D GIS maps but can also build the same. Similar to 2D maps, 3D GIS maps depict objects in greater detail by adding another dimension (z). 3D technology in GIS maps is explanatory illustrations that represent the scale of real-world objects. 3D models assist appearance, survey in a large number of different domains. For instance, 3D maps can show the height of a hotel or a mountain and not just its location. The 3D tools have to be used along with 2D GIS and then imagined in a 3D setting.

Over the years, GIS has made a significant impact in creating mapping as an essential tool to solve problems. Conventionally, GIS information was based on a two-dimensional recording, which apparently limited its usage in most applications. Incorporating 3D technology in GIS will customize the whole experience, make it more personal and enable detailed visualization. 

### **MapMint before GSoC 2021**
With the current state of MapMint Software the user can import and store vector and raster GIS data, visualize, share maps, query database server and WMS / WFS external, publish geographic data in the form of WMS, WFS and WMTS, treat and edit data source style, compose and save maps in the form of projects. The interoperability of MapMint is provided by the standards used and implemented. It is thus possible to interact with data and services. MapMint application is not only accessible from a web browser but also from a desktop client type QGIS.

### **Updates in MapMint during GSoC 2021**
Integrated 3D scene builder as WPS services within MapMint administration User Interface.

Now the user can easily create 3D Point Cloud scene using multiple set of images from the same scene. 3D Point Cloud generation was done using [Structure From Motion](https://github.com/Sandeep10021/mapmint/wiki/StructureFromMotion) algorithm.

![UIView](https://github.com/Sandeep10021/mapmint/blob/master/images/UIView.jpg)
<p align="center" ><font size="7"><b>Overview of MapMint UI for 3D Point Cloud Generation</b></font></p>

### **Future Opportunities**
With the increase in applications of 3D scene there are huge opportunities coming along with it. One can convert this Point Cloud model into Mesh model and can even color them for presentation. There are various functionality that can be added in order to process the model such as Sharpening, Masking, Smoothing etc. Further one can even extend this 3D scene generation support for raster data as well that can be used in various applications.

### **Testing 3D Point Cloud Generation**
* As MapMint User Interface()
* As Flask Web Application()













