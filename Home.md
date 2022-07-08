# [UPDATE] UPDATE NOTES

## General Information
None


## Specification

### Update a note
* Summary
* Item description
* Item operations
* Internal Specification
   * Schema, data

### Term
| Term     |   Description 
|----------|:-------------:|
| Categories |  Folders contain labels |
| Label |    A label which is attached to notes   |
| Note | A note created by users |
| Tooltip | The Text Editor |

### Screen
![note-update drawio](https://user-images.githubusercontent.com/107898920/177927405-6ab71a81-7b4a-4a19-afda-3bfcd3a93666.png)
![delete-note-popup drawio](https://user-images.githubusercontent.com/107898920/177927456-da1bf128-f055-4d6e-a139-8e83afb004a1.png)


## Summary
* List of notes are displayed in Col 1.
* Click a note (Item 3) => the details of that note are displayed in Col 2.
* Click a note content (Item 12) => display the text editor items for users to edit the note.

## Item description
### Col 1:
* Item 1: the common category of the notes.
* Item 2: add a new note.
* Item 3: 
  * Note title.
  * Short description of the note.
* Item 4: the trash icon - to delete the note.
* Item 5: no button - cancel deleting note.
* Item 6: yes button - agree to delete note.
### Col 2:
* Item 7: labels were attached to the note.
* Item 8: the tooltip - text editor options for editing the text.
* Item 9: Rich text.
* Item 10: plain text.
* Item 11: the note tile.
* Item 12: the show error box.
* Item 13: content of the note.
* Item 14: attach file icon.
* Item 15: adding a new label button.

## Item Operations
### Col 1:
* Click Item 2 => redirect the user to the create a new note page.
* About adding a new note, refer to the [Adding a note] section.
* Click Item 4 => show a popup to confirm the delete note option.
  * In the popup: click Item 6 => remove that note in the category.
  * In the popup: click Item 5 => hide the popup.
* Click outside the popup => hide the popup.
* Click Item 3 => display the detailed information of Item 3.
* Click  Item 13 => display items to edit the note.
* Click outside of Item 13 => hide items to edit the note and stop users from editing notes.
### Col 2:
* Click Item 15 => add a new label or remove an old label.
  * About adding a new label, refer to the [Adding a label] section.
* Click Item 9 => display the Tooltip.
* Click Item 10=> hide the Tooltip.
* Item 11: can contain single-byte characters and multi-byte characters.
  * Cannot be empty.
  * If empty => display Item 12.
* Item 13: can contain single-byte characters and multi-byte characters.
  * Cannot be empty
  * If empty then save the note => display Item 12.
* Click Item 14 => user can attach image files and text files.
  * If the file is not valid => display Item 12.

## Internal Specification:
### Schema (table), Data
**1. notes Table:**

CREATE TABLE `notes`( <br>
    `id` INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY, <br>
    `user_id` INT NOT NULL, <br>
    `category_id` INT NOT NULL, <br>
    `note_title` VARCHAR(255) NOT NULL, <br>
    `note_content` LONGTEXT NOT NULL, <br>
    `is_deleted` TINYINT(1) NOT NULL DEFAULT false, <br>
    `attachment` VARCHAR(255) NULL, <br>
    `created_at` TIMESTAMP NOT NULL, <br>
    `updated_at` TIMESTAMP NULL <br>
); <br>
ALTER TABLE <br>
    `note_label` ADD CONSTRAINT `note_label_label_id_foreign` FOREIGN KEY(`label_id`) REFERENCES `labels`(`id`);

### Operations on this table:
  * Insert: when a user has created a new note.
  * Update: when a user has updated/edited a note.
  * Delete: when a user has deleted a note in the trash folder.
### Description:
  * note_title: the title of the note.
  * note_content: the content of the note can be plain text or rich text.
  * is_deleted: determine whether the note is deleted or not.
  * attachment: the attachment file path that is attached by the user.


**2. note_label Table:**

CREATE TABLE `note_label`(<br>
    `id` INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,<br>
    `note_id` INT NOT NULL,<br>
    `label_id` INT NOT NULL<br>
);<br>

### Operations on this table:
* Insert: when adding a label to a note.
* Delete: 
  * When a label is removed from a note.
  * When a label itself is deleted.
  * When a note is deleted completely in the trash.

