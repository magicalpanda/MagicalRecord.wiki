Please format all code submissions using the example provided here

    - (id) findByName:(NSString *)name inContext:(NSManagedObjectContext *)context
    {
         if (name == nil) return;

         NSArray *results = [self findAllByAttribute:@"name" withValue:name inContext:context];
         [results enumerateObjectsUsingBlock:^(id obj, NSUInteger index, BOOL *stop){

             *stop = (index > ([results count] / 2));

         }];
    
         return context;
    }


***

* Method definition should have a space:
 * after the method type (+ or -)
 * after the return parameter
* All curly braces must go on their own line AND line up with it's closing scope
 * This goes for for, while, if, else, methods. 
* All if, for, while, etc statements MUST have curly braces
 * Exceptions:
 * Quick return as the first line of a method
 * Blocks inlined with a method (the closing curly and square brace MUST align with the opening square brace
* Always be explicit about what is being tested in an if, for, while conditional
* Explicitly specify conditionals
* use dot notation where appropriate
 * NEVER use dot notation if a method is NOT defined as a property

The general code principle to follow: Code will be maintained longer than it's written, write it clean and clear while still being concise and not complex.
