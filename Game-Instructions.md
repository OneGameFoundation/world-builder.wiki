## Setup

The *OneGame* World Builder requires a connection to download assets for you to manipulate and play with. Since there are currently no active servers to download from, we can make do with a simple local server. Included in the release build is a folder named `Server`, which contains said assets.

### Requirements
Python 2.7 or higher is required.  You can download the latest version [here](https://www.python.org/downloads/)

### Server Setup 
 * In the terminal, `cd` into the `Server` folder e.g. `cd OneGame/Server`
   * On Windows, you can simply shift-right-click the folder and select *Open Powershell window here*
 * run `python -m SimpleHTTPServer`
   * For Python 3 and higher, run `python -m SimpleHTTPServer` instead

When you run the game, it should automatically fetch the files from your newly created local server.