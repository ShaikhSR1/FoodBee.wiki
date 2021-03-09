
# _**JavaDoc**_

***

JavaDoc tool is a document generator tool in Java programming language for generating standard documentation in HTML format.

**Usage:**

It generates API documentation. It parses the declarations and documentation in a set of source files describing classes, methods, constructors, and fields.Before using JavaDoc tool, user must include JavaDoc comments /**………………..*/ providing information about classes, methods, and constructors, etc. For creating a good and understandable document API for any java file user must write better comments for every class, method, constructor.
 
**Advantages:**
* JavaDoc Comments allow to see the method and the return value of that method on hover. This can save a lot of time when we code.
* JavaDoc comments all the time for predefined classes designed by Oracle. For example the ArrayList, String, or Object class. This can save time of looking at the API for these classes.
* Allows other developers to read methods and get the general idea from the user method. Developers should also read the method but the JavaDoc comments should give a good general description of user functionality.
 
**Disadvantages:**
* It can make code very messy. So, the user has to make sure the comments are concise but very detailed.
* If not written correctly then this could confuse everyone and cause mistakes for other developers code.
* It has limited features and ignores unknown tags.
* Takes time to write and needs to manage as code functionality changes.




# _**Doxygen**_
***
Doxygen is a great tool for generating documentation from source code. It can cross reference documentation and code, so that the reader of a document can easily refer to the actual code. The tool is aimed at C++, but it can also be used with PHP, Java, Python, etc.

**Usage:**

It can generate an on-line documentation browser (in HTML) and/or an off-line reference manual (in $\mbox{\LaTeX}$) from a set of documented source files. There is also support for generating output in RTF (MS-Word), PostScript, hyperlinked PDF, compressed HTML, and Unix man pages.User can configure doxygen to extract the code structure from undocumented source files. This is very useful to quickly find the user's way in large source distributions. Users can also use doxygen for creating normal documentation.

**Advantages:**

* Supports the class diagrams for the hierarchies and the cooperation context, more summary pages, optional source-code browsing ( cross-linked with the documentation ), additional tag support such as @todo on a separate page.
* Visualizes the relations between the various elements by means of include dependency graphs, inheritance diagrams, and collaboration diagrams, which are all generated automatically.
* Have consistency throughout your source code documentation.
* Generate code structure using the undocumented source files. All the user needs to do is configure it accordingly.
* The documentation is extracted directly from the sources, which makes it much easier to keep the documentation consistent with the source code.
* Can be deployed to GiHub/GitLab/Bitbucket Page.

**Disadvantages:**

* It can be a pain to set up and get working correctly. but if it is set up correctly it should be able to generate PDFs, RTFs, and DocBooks, as well as HTML.
* The HTML is not organized as well by default as JavaDocs since the index.html brings up a blank page by default.
* Inline classes and static members may need special flags to be included in documentation, and if user wants to generate a PDF he/she may has to deal with hassles of their distribution of Linux not having the needed pdflatex command (e.g. Ubuntu/Mint have had problems recently) so if he/she just apt-get install it and run , may get a screen full of errors even with a simple program.
* When installing the API, Doxygen setup can be a miserable experience.



# _**Comparison of JavaDoc & Doxygen**_

***

- The biggest advantage of using **Doxygen** is that it will have consistency throughout the source code documentation. It can also help to generate code structure using the undocumented source files. All one needs to do is configure it accordingly.
**Doxygen** has a number of features that **JavaDoc** does not offer, e.g. the class diagrams for the hierarchies and the cooperation context, more summary pages, optional source-code browsing (cross-linked with the documentation), additional tag support such as @todo on a separate page and it can generate output in TeX and PDF format.It also allows a lot of visual customization.

- Since **Doxygen** supports the standard **JavaDoc** tags it can run on any source code with **JavaDoc** comments on it. It often can even make sense to run on source code without **JavaDoc** since the diagrams and source code browsing can help understanding code even without the documentation. And since the JavaDoc tool ignores unknown tags, users can even use additional **Doxygen** tags without breaking **JavaDoc** generation.

- If a user wants to do documentation outside the IDE and run non-Java tooling then **Doxygen** is worth a try since it doesn't require any change to _Java_ code.

- As **Doxygen** supports multiple languages it is better to use this tool whereas **Javadoc** supports only _Java_.


### For the above discussions we see that Doxygen has upper hands on JavaDoc. That's why , we have chosen Doxygen as our documentation tool.
