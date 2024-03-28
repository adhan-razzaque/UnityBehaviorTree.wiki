# How-To: Make a New Behavior Tree

1. Open the Create context menu and click on “Behavior Tree” to make a new tree object
    
    <img width="416" alt="Untitled" src="https://github.com/adhan-razzaque/UnityBehaviorTree/assets/43555212/e25857e2-d3b2-4ed6-8eb9-fe0eff15715b">

2. Highlight the tree object by clicking on it

    <img width="226" alt="Untitled(1)" src="https://github.com/adhan-razzaque/UnityBehaviorTree/assets/43555212/21afdeb5-a711-4b05-bf10-5392665b9c06">

3.  Open the behavior tree editor window under Window > Behavior Tree Editor
    
    <img width="265" alt="Untitled(2)" src="https://github.com/adhan-razzaque/UnityBehaviorTree/assets/43555212/337ab08c-4009-4cfc-9725-7991e0d4df05">

4. Right-click on the editor to make new behavior tree nodes
    
    <img width="318" alt="Untitled(3)" src="https://github.com/adhan-razzaque/UnityBehaviorTree/assets/43555212/718c6f5c-d79f-456a-9829-e1ce6f93cd35">

5. Drag the lines between nodes to make connections; the connection order matters for composites
    
    <img width="607" alt="Untitled(4)" src="https://github.com/adhan-razzaque/UnityBehaviorTree/assets/43555212/4bcfb434-4e4e-4004-a656-ae6914635b62">
    
6. Drag and drop the behavior tree into an AI Controller component 
    
    <img width="311" alt="Untitled(5)" src="https://github.com/adhan-razzaque/UnityBehaviorTree/assets/43555212/4b3eea93-0146-43ea-ae25-a1b1bff8fdbc">

    
Note: You can make new actions by inheriting from `ActionNode`