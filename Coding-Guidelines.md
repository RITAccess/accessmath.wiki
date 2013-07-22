These are the "guidelines" that we should follow.
#### Method declarations should be written the following way.
```
- (void)methodName:(id)param moreOfMethodName:(id)param
```
* Space after the class/instance identifier
* No space after return type
* Camel case starting with a lower case for names of methods
* Method names should clearly express the functinality of method and remove ambiguity

#### Braces should follow inline for methods and egyptian otherwise
```
// Methods
+ (instanceType)new
{

}
// for if else block etc...
for (int i = 0; i < 10; i++) {

}
```
* For egyptian style there should be a space before the opening bracket

#### For loop and conditionals
* Space after for/if before condition
* No space inside ```()```
* Space after ```;``` inside for loop

#### Variables
* Method parameters should start with a lowercase and no more then two words
* If methods parameters should be camel case
* Properties should start with a lowercase and be camel case
* Properties should be accessed with the ```_``` syntax
* Properties in the header are expected to be publicly used and should be documented, if they should be private they can be declaired in a class extention in the .m file
* Private instance variables should be declaired in the .m file
* Private instance variables should start with an ```_```

#### Documentation
* Public methods should be documented in the header like follows

```
/**
 * Your discription will go here, the first 80 characters should be
 * brief and quickly discribe functinality.
 *
 * Any further discription should be one return below the disctiption
 * and will cover more indepth usage examples.
 * 
 * @param number - Use @param to describe parameters
 * @return describe the return value
 */
 - (NSString *)myMethod:(NSInteger)number;
```
* Properties should provide a brief description in the same formate
* Inline comments should provide clairty to anything that may be ambiguous, code should be broken up well enough that lines shouldn't need more explaining beyond method names

##### Any questions regarding clarification can be expressed in the discussion issue [#89](https://github.com/ritaccess/accessmath/issues/89)