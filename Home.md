## Test Case 1(Passed)

Test Case ID: 01  
Test Case writer: Timo Jetsonen  
Date: 22.1.2015

Search function testing

### Pre State:  
Firefox  
User: asdf@asdf.fi  
Pass: jorma666   

### Test Case Steps:  

1. Sign in to Contriboard
2. Click create board button and name it as you like
3. Repeat board creation 20 times
4. Type into search field a board name or part of it
5. Type into search field something that doesnt match any of the board names
7. Repeat steps four and five 20 times each
8. Check if correct boards are displayed as search result

If all search results are correct: PASS , otherwise: FAIL  


  
## Test Case 2(FAILED 7/10)

Test Case ID: 02  
Test Case writer: Timo Jetsonen  
Date: 01.02.2015

AMD Phenom(tm) X6 1055T 2.80GHz  
8Gt RAM  
Windows 7 64-bit      

Selecting multiple boards and opening one of them  

### Pre State:  
Firefox  
User: asdf@asdf.fi  
Pass: jorma666  
Signed in to Contriboard using above info  
20 different boards created     

### Test Case Steps: 

1. Select 10-15 boards out of 20 by pressing the icon in the upper right corner of every board.
2. Click in the middle of one of the selected boards in order to open it.
3. Try to select other boards in rapid succession immediately after step 2.
4. Check if any of the boards displays
5. Repeat steps 1-4 10 times

If boards open up and are displayed correctly every time: PASS otherwise FAIL  

Test failed 7/10. The board layout freezes and requires log out in order to restore functionality.  

## Test Case 3(PASSED)

Test Case ID: 03  
Test Case writer: Timo Jetsonen  
Date: 01.02.2015

AMD Phenom(tm) X6 1055T 2.80GHz  
8Gt RAM  
Windows 7 64-bit  

Creating ticket with 2 simultaneously logged in users  

### Pre State:  
Firefox  
User: asdf@asdf.fi  
Pass: jorma666  
2 users signed in to Contriboard using above info  
1 board created     

### Test Case Steps: 

1. Both users click in the middle of the same board to select and open it.  
2. One of the 2 users clicks the Create Ticket button located in upper right corner of the layout.  
3. The user names the ticket as he/she likes and presses Create button.  
4. The user who did not create the ticket refreshes the browser window to see if the ticket is displayed in the board.  
5. Repeat steps 2-5 10 times. 

If the ticket appears correctly on the board everytime: PASS, otherwise FAIL

 

## Test Case 4(PASSED)

Test Case ID: 04  
Test Case writer: Timo Jetsonen  
Date: 01.02.2015

AMD Phenom(tm) X6 1055T 2.80GHz  
8Gt RAM  
Windows 7 64-bit      

Testing layout scalability on firefox 

### Pre State:  
Firefox  
User: asdf@asdf.fi  
Pass: jorma666  
Signed in to Contriboard using above info  

### Test Case Steps:
1. Click your browser to windowed mode by pressing the middle top right button on firefox.    
2. Drag the edges of your browser to make it around 50% of fullscreen size and observe changes in the layout.  
3. Drag the edges again to make it even smaller horizontally and vertically and again observe the changes in the layout.  

If the layout stays in comprehensible order considering the placement of elements, at least on 25% from its original fullscreen size: PASS, otherwise FAIL.  

PASS, although on very small window sizes, the leftmost toolbar gets hidden away, without possibility for scrolling up and down to reveal it and the question mark icon overlaps other icons on the toolbar.  


## Test Case 5(FAILED)

Test Case ID: 05  
Test Case writer: Timo Jetsonen  
Date: 01.02.2015

AMD Phenom(tm) X6 1055T 2.80GHz  
8Gt RAM  
Windows 7 64-bit      

Typing ticket headings ~200 characters long.  

### Pre State:  
Firefox  
User: asdf@asdf.fi  
Pass: jorma666  
Signed in to Contriboard using above info.
At least one board is created.  

### Test Case Steps:

1. Select a board by clicking in the middle of it in order to display it.
2. User clicks the Create Ticket button located in upper right corner of the layout. 
3. Type into the heading field a text ~200 characters long (with spaces or without) and press Create button.
4. Repeat steps 2-3 10 times.

If the ticket appears and is displayed properly without any problems: PASS , otherwise FAIL.  

FAILED, if the heading includes spaces, the text is properly shortened and cut, but when the heading has no spaces, it escapes the ticket element everytime. For example, if the title is a one long compund word over 30 characters long, this might be a problem.  

## Test Case 6(PASSED)

Test Case ID: 06  
Test Case writer: Timo Jetsonen  
Date: 02.02.2015

AMD Phenom(tm) X6 1055T 2.80GHz  
8Gt RAM  
Windows 7 64-bit      

Naming boards ~200 characters long.   

### Pre State:  
Firefox  
User: asdf@asdf.fi  
Pass: jorma666  
Signed in to Contriboard using above info.  

### Test Case Steps:  

1. Create new board by clicking the Create board icon on top right corner.
2. Type into the text field a board name ~200 characters long with spaces and press Create.
3. Create new board again and this time dont use spaces.
4. Repeat steps 1-3 by creating 5 without and 5 names with spaces.  

If overly long board names are cut properly every time and they dont escape the element: PASS , otherwise FAIL.  

## Test Case 7(PASSED)

Test Case ID: 07  
Test Case writer: Timo Jetsonen  
Date: 02.02.2015

AMD Phenom(tm) X6 1055T 2.80GHz  
8Gt RAM  
Windows 7 64-bit      

Testing magnet feature functionality with 2 simultaneous users.  

### Pre State:  
Firefox  
User: asdf@asdf.fi  
Pass: jorma666  
Signed in to Contriboard using above info.
At least one board created.  

### Test Case Steps:  

1. Both users select the same board by clicking in the center of it.
2. One of the users creates a new ticket by pressing the Create ticket button and names it.
3. The same user presses the magnet icon on the top toolbar.
4. This user now moves the ticket to a random position on the board.
5. The other user refreshes his/hers browser window.
6. Repeat 10 times alternating between users.

If boards are displayed at the right position for both users every time: PASS , otherwise FAIL.  

## Test Case 8(FAILED)

Test Case ID: 08  
Test Case writer: Timo Jetsonen  
Date: 02.02.2015

AMD Phenom(tm) X6 1055T 2.80GHz  
8Gt RAM  
Windows 7 64-bit      

Deleting multiple boards at the same time, after backing out from deleting option.    

### Pre State:  
Firefox  
User: asdf@asdf.fi  
Pass: jorma666 
Signed in to Contriboard using above info.   
At least 5 boards created  
  
### Test Case Steps:

1. Select 2 random boards by clicking the check icon on each of them.
2. Press the trashcan icon on the top toolbar. 
3. Click the cross to back out from the deleting option.
4. Open one of the other boards by clicking it on the center.
5. Close the board you opened by pressing Boards button on left toolbar and return to the main board view.
6. Select the 2 boards you previously selected and try to delete them.
7. Repeat 10 times(create more boards if needed by pressing the create board button).

If you successfully delete the 2 selected boards every time: PASS , otherwise FAIL.    

FAIL: After returning to the board view and selecting the 2 originally selected boards, the trash can icon disappears. You can refresh the page and the problem is solved or you can delete them one by one, but you cannot delete them together.  

## Test Case 9(FAILED)

Test Case ID: 09  
Test Case writer: Timo Jetsonen  
Date: 02.02.2015

AMD Phenom(tm) X6 1055T 2.80GHz  
8Gt RAM  
Windows 7 64-bit      

Escaping critical special characters in password field, while registering to Contriboard.    

### Pre State:  
Firefox  
 
### Test Case Steps:

1. Press register on Contriboard login screen.
2. Type into the email field something@something.com
3. Type special characters into the password field, for example: some§thing£ , atleast 8 characters
4. Type the same text for the Confirm password field.
5. Press register button.
6. Repeat these steps 10 times while using different inputs, containing special characters, for the password fields.

If registeration fails every time and the special characters are escaped properly each time: PASS , otherwise FAILED.  

FAILED: Atleast characters * ,( , / , + , % , & , ; , < got through. 

## Test Case 10(PASSED)

Test Case ID: 10  
Test Case writer: Timo Jetsonen  
Date: 02.02.2015

AMD Phenom(tm) X6 1055T 2.80GHz  
8Gt RAM  
Windows 7 64-bit      

Share functionality testing.    

### Pre State:  
Firefox  
User: asdf@asdf.fi  
Pass: jorma666   
Signed in to Contriboard using above info.   
 
### Test Case Steps:

1. Create a board by pressing the create board button and name it as you like.
2. Select the board by clicking the checkbox on its upper right corner.
3. Press the note icon on top toolbar.
4. Press generate button.
5. Press copy button.
6. Open new browser window and paste it into the address field with ctrl + v and press enter.
7. Type asdf@asdf.fi in the username field.
8. Repeat 10 times.

If the generated link works everytime PASS m otherwise FAIL  

## Test Case 11(PASSED, because most critical <>, ; and "" are escaped )

Test Case ID: 11  
Test Case writer: Timo Jetsonen  
Date: 04.02.2015

AMD Phenom(tm) X6 1055T 2.80GHz  
8Gt RAM  
Windows 7 64-bit      

Escaping cricital special characters in email field, while registering to Contriboard.    

### Pre State:  
Firefox  
 
### Test Case Steps:

1. Press register on Contriboard login screen.
2. Type special characters into the email field for example: some;thing@something.com
3. Type something into the password field, atleast 8 characters
4. Type the same text for the Confirm password field.
5. Press register button.
6. Repeat these steps 10 times while using different inputs, containing special characters, for the email field.

If registeration fails every time and the special characters are escaped properly each time: PASS , otherwise FAILED.  

## Test Case 12(PASSED)

Test Case ID: 12  
Test Case writer: Timo Jetsonen  
Date: 04.02.2015

AMD Phenom(tm) X6 1055T 2.80GHz  
8Gt RAM  
Windows 7 64-bit      

Editing board name and providing link for another user.   

### Pre State:  
Firefox 
User: asdf@asdf.fi  
Pass: jorma666   
Signed in to Contriboard using above info.  
 
### Test Case Steps:

1. Create board by pressing the Create board button on top right corner and name it as you like and press Create.
2. Select the board with the check icon.
3. Click the note icon on top toolbar.
4. Press generate.
5. Press copy.
6. Give the board a new name.
7. Press Save changes.
8. Open new browser window and paste the generated link into the address bar.
9. Type asdf@asdf.fi and click sign in.
10. Repeat 10 times with different boards.

If correct board shows up with changed name everytime: PASS otherwise FAIL.  

## Test Case 13(FAILED)

Test Case ID: 13 
Test Case writer: Timo Jetsonen  
Date: 04.02.2015

AMD Phenom(tm) X6 1055T 2.80GHz  
8Gt RAM  
Windows 7 64-bit      

Testing layout functionality(Firefox), concerning selecting boards.  

### Pre State:  
Firefox  
User: asdf@asdf.fi  
Pass: jorma666  
     
### Test Case Steps: 

1. Create board by pressing the Create board button on top right corner and name it as you like and press Create.
2. Select the board with the check icon.
3. Click the board on the middle of it to open it.
4. Press Boards on the left toolbar.
5. Select the same board again with the check icon.
6. Repeat these steps 10 times.

If trashcan and note icons appear on the top toolbar in step 5: PASS, otherwise FAILED.  

FAILED: Icons disappear everytime, because the site thinks the board is selected, when it is not and vise versa.  

## Test Case 14(FAILED)

Test Case ID: 14  
Test Case writer: Timo Jetsonen  
Date: 04.02.2015

AMD Phenom(tm) X6 1055T 2.80GHz  
8Gt RAM  
Windows 7 64-bit      

Testing layout functionality(Chrome), concerning selecting boards.  


### Pre State:  
Chrome  
User: asdf@asdf.fi  
Pass: jorma666  
Signed in to Contriboard using above info  


### Test Case Steps: 

1.Create board by pressing the Create board button on top right corner and name it as you like and press Create.  
2. Select the board with the check icon.  
3. Click the board on the middle of it to open it.  
4. Press Boards on the left toolbar.  
5. Select the same board again with the check icon.  
6. Repeat these steps 10 times.  

If trashcan and note icons appear on the top toolbar in step 5: PASS, otherwise FAILED.    

FAILED: Icons disappear everytime, because the site thinks the board is selected, when it is not and vise versa.  

## Test Case 15(PASSED)

Test Case ID: 15  
Test Case writer: Timo Jetsonen  
Date: 04.02.2015

AMD Phenom(tm) X6 1055T 2.80GHz  
8Gt RAM  
Windows 7 64-bit      

Verifying information stored in website cookies is not in readable format.  


### Pre State:  
Firefox 
User: asdf@asdf.fi  
Pass: jorma666  
 
### Test Case Steps: 

1. Sign in to Contriboard using pre state info.
2. Press the icon with three lines on your firefox browser.
3. Select settings/asetukset.
4. Select security/tietosuoja.
5. Click show cookies/näytä evästeet.
6. Type contriboard to the search field.
7. Check if the content of the cookies are in readable format.

If content is in non-readable format: PASS , otherwise FAIL   

        