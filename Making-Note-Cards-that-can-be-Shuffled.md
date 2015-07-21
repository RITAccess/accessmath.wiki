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

* Finally, in order to make them both clickable and draggable, we start with the touchesBegan method, and count the number of taps the user makes.

        - (void) touchesBegan:(NSSet *)touches withEvent:(UIEvent *)event{
            _tappedTwice = NO;
            UITouch *touch = [touches anyObject];
            CGPoint scenePosition = [touch locationInNode:self];
    
            SKNode *checkNode = [self nodeAtPoint:scenePosition];
           /*
           Checks to see if the node being clicked is the SKSpriteNode for the paper itself, and thus 
           checks to see if it is being dragged or being double clicked to transition to another page.
           */
           if(checkNode && ([checkNode.name hasPrefix:@"newNode"])){
                if([touch tapCount] == 2){
                //this sends it to the Notes section of the app.)
                _tappedTwice = YES;
                NotesSection *nn = [[NotesSection alloc] initWithSize:CGSizeMake(1024, 768)];
                SKView *view = (SKView *) self.view;
                SKTransition *doors = [SKTransition doorsOpenVerticalWithDuration: 0.5];
               [view presentScene:nn transition:doors];
           }
           else if([touch tapCount] == 1 && !_tappedTwice){
             _activeDragNode = (SKSpriteNode *)checkNode;
             //The following two lines brings the selected note card to the foremost view.
            [checkNode removeFromParent];
            [self addChild:checkNode];
           }
        }


If it is being dragged, touchesMoved is called. The following code allows for the dragging to be a seamless movement controlled by the user.

        -(void)touchesMoved:(NSSet *)touches withEvent:(UIEvent *)event{
            if(_activeDragNode != nil){
               UITouch *touch = [touches anyObject];
               CGPoint scenePosition = [touch locationInNode:self];
               CGPoint lastPos = [touch previousLocationInNode:self];
        
               CGPoint newLoc = CGPointMake(_activeDragNode.position.x + (scenePosition.x - lastPos.x),   
                                            _activeDragNode.position.y + (scenePosition.y - lastPos.y));
        
               _activeDragNode.position = newLoc;
            }
    
        }

Lastly, in touchesEnded, the only thing needed is this: _activeDragNode = nil;

http://www.boxesofbabies.com/tutorial/detail/6/Dragging-Sprites-Around-In-SpriteKit