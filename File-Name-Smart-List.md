## Question:
I am looking for a smart list that will show me all the books that have the naming convention of `{<series>} V{<volume0>} {<number3>}` is that possible ?

## Answer:
In smart lists you can refer to other fields. By double-clicking the text box you can Insert fields like `{Series}`. The problem is that it only works with the first field.

My other though was to use Regular Expression, but in that mode it doesn't replace the fields by their values.

So the only solution is to use Expression, these are python code you can use. It would have been simpler if it supported f-strings, but this is python 2.7.

This will match the following book `One Piece Vol.2003 Ch.001 - [Romance Dawn]`. The pattern is `{Series} Vol.{Volume} Ch.{Number} - [{Title}]`. Here is the query for the smart list in ComicRack.

    Name "FilePath is Correct"
    Match [Expression] is true "\"{} Vol.{} Ch.{:03d} - [{}]\".format({Series}, {Volume}, int({Number}), {Title}) in {FilePath}"

### Explanation

You need to choose Expression is true, the complete expression is `"{} Vol.{} Ch.{:03d} - [{}]".format({Series}, {Volume}, int({Number}), {Title}) in {FilePath}`

This part `"{} Vol.{} Ch.{:03d} - [{}]"` is your pattern. The `:03d` is for the zero padding to 3 char. Every pair of `{}` will be replaced by what is inside the later format command.

This part `.format({Series}, {Volume}, int({Number}), {Title})` is what to replace inside the previous section for every pair of `{}`. They are in order  of apparence. Because of the zero-padding in the previous part, the Number need to be wrapped in an `int()`. These fields are taken directly from the Insert Field menu.

In this last part `in {FilePath}` it will compare the first parts with the File Path. So it is basically a contain.

Once all the fields are replaced, with my above example, you will have the following python code: `"{} Vol.{} Ch.{:03d} - [{}]".format("One Piece", "2003", 1, "Romance Dawn") in "One Piece Vol.2003 Ch.001 - [Romance Dawn]"`

Based on all this you can modify to fit your needs. Changing the pattern in the first part, and removing fields in the last part. Copy/Paste this in ComicRack to get the list for your specific requests.

    Name "FilePath is Correct2"
    Match [Expression] is true "\"{} V{} {:03d}\".format({Series}, {Volume}, int({Number})) in {FilePath}"