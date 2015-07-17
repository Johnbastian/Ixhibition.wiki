It is encouraged to develop and use packages that utilise Ixhibition, especially packages that add more  animation sets and ones that provide additional functionality. However, in an attempt to streamline and standardise this such that multiple packages could be used in a project, a set of guidelines are provided.

##General Guidelines
These guidelines apply to all packages:

1. The package should request for an instance of ixhibition to be passed in as the parameter when the package is instantiated. E.g.

    ```javascript
    var ixb = Ixhibition();

    //Do either:
    MyPackage(ixb); //Useful for packages only dealing with simple animation options
    //Or
    var mypackage = MyPackage(ixb); //Used for all other types of packages
    ```

2. It is not advised to modify the Ixhibition object itself, including adding more functions, changing functions, and deleting functions. Ixhibition has been developed in an encapsulated and self-contained format, and therefore any modification to the object may have unintended consequences. The only form of acceptable interaction is through the provided functions from the object.

3. It is strongly recommended to provide documentation for the package if the package is intended to be
for public use (should go without saying).