https://github.com/Cath2Bcn/tusfotos/tree/master/src/pages

There are 6 pages.
Each page is a body of the layout.
Each page is a React component.

The different pages are:
1- **Home page**: (https://github.com/Cath2Bcn/tusfotos/blob/master/src/pages/Home/Home.jsx)
This page would let the user:
# specify the localization from where the app will take the fotos (AWs, local)
# specify criteria to select fotos (date, hashtags)
There is a submit button to launch the selection in a database (right now simulated by the JSON file).

2- **Grid Page**: (https://github.com/Cath2Bcn/tusfotos/blob/master/src/pages/GridFotos/GridFotos.jsx)
This page would display the set of fotos in a grid.
The scroll would paging the fotos.
The DoubleClick on a foto would open the simple view page ().

3- **Simple page**: (https://github.com/Cath2Bcn/tusfotos/blob/master/src/pages/OneFoto/OneFoto.jsx)
This page display the first foto of the fotos selection or the doubleclicked foto from the grid.
The scroll would move to the next or the before foto from the fotos selection.
