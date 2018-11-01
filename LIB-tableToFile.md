This library saves and loads tables from files.
### Documentation:
    load(string: path)
      Returns the table stored in a given path.
    save(table, string: path)
      Saves the table in a file located in a given path

### Usage:
    local ttf=require("tableToFile")

    --Saving
    local data={"a","b"}
    ttf.save(data,"/tmp/dataTable.txt")

    --loading
    local data=ttf.load("/tmp/dataTable.txt")