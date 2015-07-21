**Making the note cards movable and clickable**

* Creating the outline for the cards is simple; just create an SKSpriteNode with a lightly larger frame and make it the parent of the child the note card (of whatever image/color). I came up with this way when I could not find a simpler way to create an outline for the note card I was viewing, and I did not want them to look like they were merging into one form every time they came into contact with one another.

    SKSpriteNode *pap = [self paperNode];
        pap.position = CGPointMake(CGRectGetMidX(outline1.frame), CGRectGetMidY(outline1.frame));
        
        outline1 = [self outlineNode];
        [outline1 addChild:pap];

 