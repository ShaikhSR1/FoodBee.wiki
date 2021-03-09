
**Comparison of JavaDocs & Doxygen**

- The biggest advantage of using **Doxygen** is that it will have consistency throughout the source code documentation. It can also help to generate code structure using the undocumented source files. All one needs to do is configure it accordingly.
**Doxygen** has a number of features that **JavaDoc** does not offer, e.g. the class diagrams for the hierarchies and the cooperation context, more summary pages, optional source-code browsing (cross-linked with the documentation), additional tag support such as @todo on a separate page and it can generate output in TeX and PDF format.It also allows a lot of visual customization.

- Since **Doxygen** supports the standard **JavaDoc** tags it can run on any source code with **JavaDoc** comments on it. It often can even make sense to run on source code without **JavaDoc** since the diagrams and source code browsing can help understanding code even without the documentation. And since the JavaDoc tool ignores unknown tags, users can even use additional **Doxygen** tags without breaking **JavaDoc** generation.

- If a user wants to do documentation outside the IDE and run non-Java tooling then **Doxygen** is worth a try since it doesn't require any change to _Java_ code.

- As **Doxygen** supports multiple languages it is better to use this tool whereas **Javadoc** supports only _Java_.
