Between SAGA-GIS versions 2.1.0 and 2.1.1+, parameter names for the `Slope, Aspect, Curvature` module has changed. Additions include:
* `clong` - longitudinal curvature (Zevenbergen and Thorne refer to this as profile curvature
* `ccros` - cross-sectional curvature (Zevenbergen and Thorne refer to this as plan curvature

It appears that when using the method `poly2zevenbergen` with SAGA GIS v 2.1.1+, the user may now be referring to "profile curvature" as "longitudinal curvature" and "plan curvature" as "cross-sectional curvature".

For an ongoing discussion of these methods and parameters, see:
http://sourceforge.net/p/saga-gis/discussion/354013/thread/e9d07075/?limit=25#5727

