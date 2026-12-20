# WhoHasIt
> Have you ever lent something and forgotten who has it? Maybe you just completely forgot about it and years later you're searching your garage for a drill that you swear you used to have, but has mysteriously vanished.

This is a development version and not intended for general use. If you use it and it breaks please let me know how so I can make sure I include it in my todo list.

> as a person who lends a lot of items, I want to be able to record the items I've lent and who I have lent them to. This will help me track my items and who I need to speak to when I want them back.

* Terminal app
* List outstanding loans
* Item name + borrower's name
* Record returned loans - removes the item from the list
* Returned item can be loaned to someone else

## Rules
* Single user
* All active loans pair an item to a borrower
* Item and borrower names ignore spaces at both ends
* Item and borrower names that only contain whitespace or are empty are rejected
* The item label is used to identify one object:
  * Item labels are normalised to lowercase for label matching
  * Displayed names retain the capitalisation entered by the user
* Entries for a loaned item are rejected and the original loan remains unaffected
* Borrowers can borrow more than one item
* Listing all active loans displays item and borrower once per loan
* Returns are recorded by the item label
  * If the item is not loaned, reject the return without affecting the active loans
  * Once an item is returned it can be loaned again
* Loan records are saved locally:
  * The loan record starts empty and displays a meaningful message to the user
  * Loan records are retained between app reloads/restarts
  * If existing data cannot be read, a change cannot be saved, or a record cannot be updated then a meaningful error message must be displayed
  * If an error occurs during an action, existing records must remain unaffected
* If there are no loan records to display then the app should state this instead of just returning a blank result

## Out of Scope
* Accounts
* Syncing
* Reminders
* Due dates
* Loan history
* Searching and filtering
* GUI

## A Successful App
* Jill wants to borrow a drill from me
* I open whohasit in my terminal and list my current active loans
* The drill is not listed, so I expect to be able to find my drill in my garage
* My drill is right where it should be
* I enter the drill into the item field and Jill into the borrower field - the app updates to show the new entry
* I hand my drill over to Jill

**Two days later**

* Dan asks to borrow my drill
* Being the forgetful person I am, I open whohasit and try to enter the item and borrower name
* I enter Drill into the item field and Dan into the borrower field
* The entry is rejected - the item already has an active loan
* I open the active loan list and see the drill is loaned to Jill - silly me!

**Five days later**

* Jill returns the drill to me
* I open the app and enter the screwdriver as returned
* The app rejects the return, the screwdriver does not have an active loan - silly me!
* I enter the drill as returned
* The drill is removed from the active loan list - thanks Jill!

**I call Dan**

* The drill is available now, Dan still needs it
* I enter the "&nbsp;&nbsp;&nbsp;&nbsp;Drill&nbsp;&nbsp;&nbsp;&nbsp;" into the item field and "&nbsp;&nbsp;&nbsp;Dan&nbsp;&nbsp;`" into the borrower field - the cat jumped on my keyboard!
* The app correctly displays the text as "Drill" and "Dan" and records the item name and borrower name correctly in storage
