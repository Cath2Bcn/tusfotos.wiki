https://github.com/Cath2Bcn/tusfotos/tree/master/src/pages

There are 6 pages.
Each page is a body of the layout.
Each page is a React component.

The different pages are:

1- **Home page**: (https://github.com/Cath2Bcn/tusfotos/blob/master/src/pages/Home/Home.jsx)
This page would let the user:
-- specify the localization from where the app will take the fotos (AWs, local)
-- specify criteria to select fotos (date, hashtags)
There is a submit button to save the selection in a database (right now simulated by the JSON file) and to navigate to the Grid.
Instead of saving data in a DB, maybe it could be better to use a hook useMemo() because they will not change along the use in the web.

2- **Grid Page**: (https://github.com/Cath2Bcn/tusfotos/blob/master/src/pages/GridFotos/GridFotos.jsx)
This page would display the set of fotos in a grid. Right now, fotos are hardcoded in the page.
The scroll would paging the fotos.
The DoubleClick on a foto would open the simple view page.

3- **Simple page**: (https://github.com/Cath2Bcn/tusfotos/blob/master/src/pages/OneFoto/OneFoto.jsx)
This page display the first foto of the fotos selection or the doubleclicked foto from the grid.
The scroll would move to the next or the before foto from the fotos selection.

4- **List page**: (https://github.com/Cath2Bcn/tusfotos/blob/master/src/pages/ListFotos/DataList.jsx)
This page list the information of fotos defined in the JSON file.

5- **Table Page**: (https://github.com/Cath2Bcn/tusfotos/blob/master/src/pages/TableFotos/DataTable.jsx)
This page display fotos in a table, one row by foto, from the JSON file.

6- **About Page**: (https://github.com/Cath2Bcn/tusfotos/blob/master/src/pages/About.jsx)
This page would display information of the application (TBD).

