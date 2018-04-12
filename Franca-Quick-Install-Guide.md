## Overview

Franca comes as a set of Eclipse plugins, which are based on several features from
Eclipse Modeling project. You may fork the sources or download the latest update
site from the *Download* section.


## How to install from update site

Install Franca from scratch by following these steps:

1. Use the [Eclipse Installer](https://wiki.eclipse.org/Eclipse_Installer) to install the _Eclipse DSL Tools_ edition of _Eclipse Oxygen 2_. Alternatively, download the distribution _Eclipse IDE for Java and DSL Developers_ from [here](https://www.eclipse.org/downloads/packages/release/Oxygen/2) and install it manually.
  * Note: Franca works best with Java 8 (but most features will also work with Java 7).
  * This installation will also work with different Eclipse distributions, e.g. the _Eclipse Modeling Tools_ distribution or some proprietary IDE compilation. In some cases, it might be needed to add _http://download.itemis.com/updates/releases_ to the list of available sites (select _Window > Preferences... > Install/Update > Available Software Sites_). Afterwards you might have to install "Eclipse Xtend" (latest 2.11.x release) from Eclipse Marketplace.

2. Start _eclipse.exe_ and create a new workspace.

3. Some Franca extensions depend on additional Eclipse plugin packages. Install them now, if you plan to install the extension.
  * For the _Franca UI Add-ons_: You need a feature of the _KIELER_ open-source framework. Select _Help > Install new software..._ and choose the following update site: _http://rtsys.informatik.uni-kiel.de/~kieler/updatesite/release_pragmatics_2017-02-04_. Install the feature _KIELER Lightweight Diagrams - Developer Resources & Examples_, version 0.42.2 or later from this update site (for installing this with older Franca versions, see section _Installing older versions_ below). This will force the installation of ELK (Eclipse Layout Kernel).
  * For _D-Bus Introspection_ support: There is an update site on the [dbus-emf-model homepage](https://github.com/kbirken/dbus-emf-model). Install the model.emf.dbusxml plugin via _Help > Install new software..._ using the following update site link: _http://kbirken.github.io/dbus-emf-model/releases/_ (this won't work in the browser). Use Franca 0.9.2 together with dbus-emf-model 0.8.0.
  * For _OMG IDL_ support: Install the _idl4emf_ package via _Help > Install new software..._ using the following update site link: _http://franca.github.io/franca/update_site/thirdparty_ (this won't work in the browser). Deactivate option _Group items by category_ if the item _idl4emf_ is not visible.
  * For _Google Protobuf_ support: Install the _Protobuf Buffer Editor_ package via _Help > Install new software..._ using the following update site link: _http://franca.github.io/franca/update_site/thirdparty_ (this won't work in the browser). Deactivate option _Group items by category_ if the item _Protobuf Buffer Editor_ is not visible.

4. [Download](https://drive.google.com/drive/folders/0B7JseVbR6jvhazEtRDVsSk9mX1k) the latest Franca update site archive from the _Releases_ folder on Google Drive. Alternatively, there is an online p2 repository [http://franca.github.io/franca/update_site/releases](http://franca.github.io/franca/update_site/releases) (note that the link does not work in the browser, only within Eclipse and other p2 clients).

5. Select _Help > Install New Software ..._, click _Add_ and select _Archive..._. Open the zipped update site downloaded before and complete the installation process.
  * For Franca 0.9.x and later: Install the features _Franca Runtime_ and _Franca UI_.
  * Optionally install the _Franca Providers Deployment_ (since Frana 0.13.0). This will provide the provider/instance deployment extension. In Franca 0.12.0 or earlier this was a mandatory part of the _Franca Runtime_ feature.
  * Optionally install the _Franca User Interface Add-ons_. This will provide a graphical view for Franca interface contracts.
  * Optionally install the features _Franca D-Bus support_ and _Franca D-Bus support UI_. Refer to the Franca User Guide for more information on this feature.
  * Optionally install the features _Franca OMG IDL support_ and _Franca OMG IDL support UI_. Refer to the Franca User Guide for more information on this feature.
  * Optionally install the features _Franca Google Protobuf support_ and _Franca Google Protobuf support UI_. Refer to the Franca User Guide for more information on this feature.

  For all available features you may install the SDK version instead the non-SDK version in order to additionally get the source code (useful for debugging and diving deeper into the Franca implementation).

6. Ready! Now you may create a new empty project in your workspace, add some files with extension *.fidl* and edit them with Franca's IDL editor.

If you have an old Franca User Guide, it might contain installation instructions in its _Getting Started_ chapter. These are outdated.


## Installing older versions

In general, see the [Compatibility Overview](https://github.com/franca/franca/wiki/Compatibility-Overview) page for more information about Franca versions and the compatibility to CommonAPI and other Franca-related products.

### Franca 0.10.x and 0.11.x

The Add-ons feature of Franca 0.10.x and 0.11.x requires two features _KIELER_ open-source framework. Select _Help > Install new software..._ and choose the following update site: _http://rtsys.informatik.uni-kiel.de/~kieler/updatesite/release_pragmatics_2016-02_. Install the following features from this update site:
    * feature _KIELER Lightweight Diagrams - Developer Resources & Examples_, version 0.8.x (Franca 0.10.x and 0.11.x will not install with KIELER 0.9 or later)
    * feature _KIELER Lightweight Diagrams Generic Diagram View_, version 0.2.0.

### Franca 0.9.1

Due to dependency issues, the Add-ons feature cannot be installed for Franca 0.9.1, see [issue 142](https://github.com/franca/franca/issues/142) for more information.

Franca 0.9.1 or later needs Xtend/Xtext with minimum version 2.5. However, we recommend using Xtend/Xtext 2.7.

### Franca 0.9.0 and earlier

The Add-ons feature of Franca 0.9.0 and earlier versions depends on GEF4/Zest (instead of the KIELER framework). Therefore, the following instructions apply for installation of Add-ons for 0.9.0 and earlier:
  * Install the _Graphical Editing Framework Zest Visualization Toolkit_ feature of the _GEF4 Zest_ open-source project. Select _Help > Install new software..._ and choose the following update site: _http://franca.github.io/franca/update_site/thirdparty_. GEF4 release 0.1.0.201312280305 provided by this update side is compatible with Franca 0.9.0 or earlier.

Note that this will only install with Eclipse version Kepler and earlier.


## Troubleshooting

If you experience downloads getting stuck due to server/network traffic, try to increase the download timeouts by adding the following lines to the _eclipse.ini_ file of your Eclipse installation (put them right after the -vmargs line) and restarting Eclipse afterwards:

```
-Dorg.eclipse.ecf.provider.filetransfer.retrieve.closeTimeout=9000
-Dorg.eclipse.ecf.provider.filetransfer.retrieve.readTimeout=9000
```


## Where to go from here

You may download the source snapshot of the _org.franca.examples.basic_ project now (see Download area) and import it into your workspace. See the _Getting Started_ in the Franca User Guide for more information and where to go from here.