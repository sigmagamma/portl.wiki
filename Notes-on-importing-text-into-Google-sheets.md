In order to use Google Sheets as a basis for translating files, we need to be able to import the text of a file into a single column. 
Unfortunately Google sheets tends to be very bad at this, even with tricks such as giving a non-existent separator character.
Excel is also better than google at importing text to a single column, but on the way to Google it might still remove extra spaces.
One way to fix this is to put a quote sign in the beginning of each line - this will import the line as is. You can remove it later in sheets.