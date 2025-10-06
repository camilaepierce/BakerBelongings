## Concept Design
### Concepts
1. **Original Concept Specification:**  
  
    **concept** View Items  
    **purpose** allow for stakeholders to see information about items within the inventory  
    **principle** information about the set of items can be available upon request, seeing the status of a single item, or searching through specific flags or categories   
    **state**
    a set of Items with
        a itemName String
        a lastCheckout Date 
        a available Flag
        a lastKerb String 
        a Category
        a set of Tags
    **actions**
    viewAvailable() : a set of Items  
        **effects** returns the entire subset of items that are available  

    viewItem(itemName: String) : Item  
        **requires**  itemName refers to an existing item
        **effects**  returns the listing of requested item

    viewCategory(category: String) : a set of Items  
        **effects** returns the subset of items that are in the same Category   

    viewTag(tag: String) : a set of Items  
        **effects** returns the subset of items that have the same Tags   

    viewLastCheckedoutDate(itemName: String) : a Date  
        **requires** item is a valid item within the state  
        **effects** returns a date of last checkout  

    viewLastCheckedoutFull(itemName: String) : a Date   
        **requires** item is a valid item within the state  
        **effects** returns a date of last checkout    

         
2. **AI Augmented Concept Specification**  
  
    **concept** View Items \[AI\]  
    **purpose** allow for stakeholders to see information about items within the inventory, as well as similar items to their search  
    **principle** information about the set of items can be available upon request, seeing the status of a single item, or searching through specific flags or categories   
    **state**
    a set of Items with
        a itemName String
        a lastCheckout Date 
        a available Flag
        a lastKerb String 
        a set of Categories
    **actions**
    viewAvailable() : a set of Items  
        **effects** returns the entire subset of items that are available  

    viewItem(itemName: String) : Item  
        **requires**  itemName refers to an existing item
        **effects**  returns the listing of requested item

    viewCategory(category: String) : a set of Items  
        **effects** returns the subset of items that are in the same Category   

    viewTag(tag: String) : a set of Items  
        **effects** returns the subset of items that have the same Tags   

    viewLastCheckedoutDate(itemName: String) : a Date  
        **requires** item is a valid item within the state  
        **effects** returns a date of last checkout  

    viewLastCheckedoutFull(itemName: String) : a Date   
        **requires** item is a valid item within the state  
        **effects** returns a date of last checkout   

    *AI Augmentation*  

    viewAdjacent(itemName: String) : a set of Items 
        **requires** itemName refers to an existing item  
        **effects** returns items that are similar to requested item   

    viewAutocomplete(itemName: String) : a set of Items 
        **effects** returns a set of Items with the names that are most similar to the requested itemName   

    recommendItems(interests: String) : a set of Items
        **requires** interests is natural language text of user describing their interests
        **effects** returns a set of items with a description of an activity the user could do that matches their interests 
3. User Desigin
[User Design](ui_design_ai_version.jpg)  
  
Louis decides to check the Baker Belongings inventory to see what Baker Desk has available. He logs into the site, with his easily-remembered username and password, and clicks down to the Residents inventory view. Scrolling through the list he is surprised! There are a ton of items available for checkout. It's a little overwhelming, so he uses the LLM feature to help him decide what to do. It's a sunny day outside, so he requests 'outside sporty with friends'. Only a handful of items are displayed now, including spikeball, volleyball, and sees tennis rackets. There's what he's looking for! The tennic rackets are available for checkout. Pleased, Louis heads down from his room to Baker Desk.

4. Test Cases

Test cases are mirroring the resident's journey testing mostly regular flow, then a querying with LLM support, as well as the desk journey.

5. Some issues in terms of validation would include the authorization concept. Additionally, we don't want the LLM to be broken so it can display undesired information, such as who has what to the residents, or be able to directly edit the inventory file for what residents want.