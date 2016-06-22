### Pivotal Story Format
Based on the type of story, different formats have been outlined.

#### Feature Story  
This should contain the following information

```bash
Title: (one line describing the story)
 
Narrative:
As a <type of user>  
I want <some goal> 
so that <some reason>
 
Acceptance Criteria: (presented as Scenarios)  

Scenario: Title  
Given <context>  
  And <some more context>...  
When  <event>  
Then  <outcome>  
  And <another outcome>...

Branch name: Adhere to the branch naming convention for GetMyShop.
```


**Example:**  
 
```bash 
Story Title: Users should be able to add an item to cart.  

As a Shopper  
I want to put items in my shopping cart  
So that I can manage items before I check out.  

Scenario 1:  
Given I’m a logged-in User  
When I go to the Item page  
And I click “Add item to cart”  
Then the quantity of items in my cart should go up  
And my subtotal should increment  
And the warehouse inventory should decrement 

Scenario 2:  
Where necessary, the story should provide more scenarios that cover other edge cases. For example, Scenario 2 would continue as:  

Given I’m an unauthenticated user  
When I go to the item page  
And I click “Add item to cart”  
Then I should be prompted to Log in.

Branch Name
ft-shopping-cart-121946821
```

Note: Every story title should include the word ‘should’ as opposed to ‘can’. e.g. It’s unclear whether the story “User can delete comment” is a feature or a bug. “User should be able to delete comment” or “User should not be able to delete comment” are much clearer: the former is a feature, the latter a bug.

#### Bug Story  
This should contain the following information:

```bash
Title  
A short description of the bug.

Description  
What is currently happening? What should be happening?

Instructions  
Outline the steps to reproduce/show the bug.

Resources  
Include screenshots and other assets to help explain/show the bug.
```
**Example:**

```bash
Title: Unwanted spaces should not appear between product images.

Issue
Number of products showing per row is inconsistent.

Expected  
When users view the pages containing the products, each row should contain 4 products per row. 

Instructions To Display Bug  
Visit any of the category pages and scroll to the product images.  
Some rows should display unwanted spaces in between the products.

References  
Attach a screenshot of the error caused by the bug if applicable.

Branch Name
fx-product-image-css-error-121944512
```

#### Chore Story
This should include the following information

```bash
Title   
A short description of what needs to be done.

Description  
Why is it needed? Does it help the team go faster or is it a dependency that could cause problems in the codebase if it’s not done?

Acceptance Criteria
These should include resources that would be needed to carry out the story.

Resources  
Including instructions, additional context, or other assets that help execute the chore.
```
**Example:**

```bash
Title  
Create wireframes for pages.

Description  
Wireframes will bring clarity to the proposed features to be implemented and serve as a guide as to where the elements will appear on the page.

Description
Wireframes will serve as a guide for the design of the shop creation page and shop owners dashboard.

Resources  
1. Release required document.
2. www.moqups.com 

Acceptance Criteria
1. Wireframe for shop creation page which should include the Shop name, description and Shop address.
2. Wireframe for shop owners dashboard which should include features approved for shop owners by the PO.
3. A wiki containing screenshot of the wireframes

Branch Name
ch-create-wireframes-121946821
````