``````````````shell
usage: dbtest [-f dbfile] [-e dbfile[:path]] [-q]
          [-i [<item|iig|adm|f|sf|lv|t>:]<ID>]
          [-n <name>] [-g <name>] [-1 <first>] [-c <count>]
          [-s img|vid|aud|txt|pal|phy|ins|ooi|pl|si|fi|adm|iig|fms|f|sf|lv] [-t ir|dc|sk]
          [-o datec|datem|name|nameu|type|usage] [-d asc|desc]
          [-r [<itemtype>:]<ID>] [-x [<itemtype>:]<ID>] [-a <imgpath>]
          [-p <filter>] [-y <type>]

          -f: name of database file
          -e: name of export database file and (relative) path to copy files
          -q: use queue instead of blocking wait
          -i: filter on item ID, type given by <type>:<ID> (default item ID)
          -n: filter on item name
          -g: filter on IIG name
          -1: skip first nr of items found
          -c: report max nr of items
          -s: filter on item type
          -t: filter on item subtype
          -o: order by field
          -d: order direction
          -r: remove item (same format as -i + "d" for dictionary))
          -x: export item (same format as -i)
          -a: add image(s) to database
          -p: strip this path off when adding to db (CE workaround)
          -R: removed invalid physical entries
          -z: add fake image data to database
          -y: add fake form data to database
              1: adds IIG and various form data
              2: adds default form data
              3: adds default text field form data