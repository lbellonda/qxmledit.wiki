On Linux, in the default configuration, QXmlEdit installs also two dynamic libraries in /opt/qxmledit.

Some Linux distribution for security reasons restricts the location where the dynamic libraries are searched, so if compiling yoursef QXmlEdit you should do one of:

- Install the libraries in standard paths.
- Use a script to start QXmlEdit and configure it to load the libraries from /opt/qxmledit.

To start QXmlEdit using the default installation directory you can use the following lines in a script:

    export LD_LIBRARY_PATH=/opt/qxmledit:$LD_LIBRARY_PATH
    /opt/qxmledit/qxmledit