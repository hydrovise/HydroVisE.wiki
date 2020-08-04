Data sources for HydroVisE could be an internal or external data source with the required data types.

Data sources such as data services could be defined in the **config** file as a data source for the time-series or spatial data, given that the originating data source have enabled its CORS ([Cross-Origin Resource Sharing](https://developer.mozilla.org/en-US/docs/Glossary/CORS)).

Furthermore, deployment of HydroVisE on Apache server can benefit from [GZipped](https://www.gnu.org/software/gzip/) and [Tar](https://www.gnu.org/software/tar/) file compression that enhances file transfer over network.

The network could be a local server or an http that points to a domain for example: <code>www.mydata.com/HydroVisE?config=myconfig.json </code>

In summary, if users want to use external data (CORS enabled) services compatible with the required HydroVisE [data types](https://github.com/hydrovise/HydroVisE/wiki/Supported-data-types), they can define their data sources with an external URL that can be used as a template for data acquisition. One example for this type of data source could be NOAA's NCEI (National Center for Environmental Information) Data Service.

More data types will be supported for future releases.  
