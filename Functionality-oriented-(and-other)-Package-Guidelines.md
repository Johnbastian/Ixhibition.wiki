Packages that provide additional functionality with or without animation sets should follow these requirements:

1. It is recommended that the package (object) is encapsulated and self-contained (similar to Ixhibition), and provides (public) functions in order to perform various tasks. This is not only to regulate name-space,  but also to retain and maintain control within the package itself.

2. The package may be dependent on other APIs and/or Libraries, and therefore this should be made clear within the package documentation, and possibly resolve the dependancies itself by appending the required scripts to the DOM upon package instantiation.

3. Animations should follow the [Animation-oriented Package Guidelines](https://github.com/Johnbastian/Ixhibition/wiki/Animation-oriented-Package-Guidelines) and provide (public) functions regardlessly.