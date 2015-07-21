**Making the note cards movable and clickable**

* Creating the outline for the cards is simple; just create an SKSpriteNode with a lightly larger frame and make it the parent of the child the note card (of whatever image/color). I came up with this way when I could not find a simpler way to create an outline for the note card I was viewing, and I did not want them to look like they were merging into one form every time they came into contact with one another.


        SKSpriteNode *pap = [self paperNode];
        pap.position = CGPointMake(CGRectGetMidX(outline1.frame), CGRectGetMidY(outline1.frame));
        outline1 = [self outlineNode];
        [outline1 addChild:pap]; 

* In order for them to move as one, a texture should be made of the combined objects. Creating an SKTexture is especially helpful for when the user needs to change the background color of the node.
http://stackoverflow.com/questions/19063796/confusion-skspritenode-sktexture-difference

        SKTexture *tex = [self.scene.view textureFromNode:outline1];
        newNode = [SKSpriteNode spriteNodeWithTexture:tex];
        newNode.name = @"newNode";

This can then be added as a child of “self”: [self addChild:newNode];

* Now that a texture for the node has been created, generating the change is very simple:
        
        SKTexture *tex = [self.scene.view textureFromNode:checkNode];
        SKSpriteNode *paper = [[SKSpriteNode alloc] initWithTexture:tex];
        paper.size = CGSizeMake(300, 200);
        
        SKSpriteNode *outliner = [self outlineNode];
        [outliner addChild:paper];
        
        SKTexture *newTex = [self.scene.view textureFromNode:outliner];
        
        SKAction* changeFace = [SKAction setTexture:newTex];
        
        for(SKNode *check in self.children){
            if([check.name hasPrefix:@"newNode"]){
        //this is where the actual change takes place, via the runAction ability of the SKSpriteNode
        //being viewed.
        [self runAction:changeFace];
        [check runAction:changeFace];
            }
        }