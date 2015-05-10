# Session Management

## Introduction

Sessions are a set of files and access information that are related to a work or an activity.
A file can be shared among different sessions, like a document in the real world.
The sessions help organize a timeline.

## Details

Sessions last until explicitly deactivated.

## User Interface
* Toolbar: 
 * Activate Session toggle, show/hide panel
* Tray icon: 
 * Session indicator. Menu opens session details.
* Widget in the status bar: 
 * indicates the session name and activity. Context menu opens the details

### Panel
Session/Chronology

The main entries are shown iff there are data. A maximum of n entries are shown, else a “more” link is shown.

*session:*
 * Most Recent (8 entries)
  * Today
  * Yesterday
  * Week
  * Month
  * Older
 * More...
  * Most used (8 entries)
  * More...
 * Most rated (8 entries)
  * More...
 * Folders (8 entries)
  * More...
 * Most Frequent Tags (8 entries)
  * More...


Chronology panel shows all the files, not filtered by session.

The panel has a Session/Chronology toggle and a search box to filter data. When data are filtered the top entry displays a filter icon to notify of hidden data and does not hide if no data matches the query.

The files entries when clicked opens the file, the folders opens the Open dialog in the folder.

The entries show their name (or short description if available). Their tooltip shows the details: full path, last access date, the size, the description, the tags and if it is a starred entry.

### File Edit Panel
Side panel with remarks, rate and tags (see KDE).

### Menu Bar
In the menu bar a new top level 'Session' item is created.
Menu entries:

  Command |  Detail 
--- | ----
| New Session...| Opens the session details panel and insert a new session. |
| Pause Session | Stops the current session without abandoning it. |
| Resume session| Resume the last paused session. |
| Close Session |  |
| Delete Session |  |

### Manage...
Opens the manage sessions panel.

Session data can be exported in XML format (a XSD specification should be done).


A threshold to be calculated exists, when reached at the start of the program each week a dialog asks the user if older data must be deleted. The panel can be dismissed and reactivated in the options panel.

In the welcome dialog there is a notice about the current session.

### Session handling panel
List of sessions by name and description, tags, last access, search searches all the data.
The detail of a selected session show its files (access #, tag, last access, tags)
options: new, open, delete, import, export, duplicate


###Session details panel
Fields:
* Name
* Description
* tags
* rank
* Session access list
* Files access list
* Unique files slit with details
* Last access
* Timeline

## Data model
### Tables

* **Files**
 * id, path, remarks, rate, 
* **Tags**
 * id, name, created
* **FileAccesses**
 * idfile, access data, idsession
* **Sessions**
 * id, name, rate, description, last access, creationdate
* **SessionAccesses**
 * idsession, date
* **FileTags:**
 * idtag, id file, created
* **SessionTags:**
 * idtag, idsession, created

## Design
Sessions are saved in SQL Lite database created in the user application folder. 