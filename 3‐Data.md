There will be a JSON to simulate the images database [./src/Data/ImagesJSON.js](./src/Data/ImagesJSON.js). Right now, there are only few images, set manually, used to list data (list or table).

The sructure of data is an Array of Images.
Each Image is a literal object with the following information:
-   id: integer
-   src file: text
-   date: date format
-   hashtags: array of hashtag : each hashtag is a pair {key,value}
-   (localization: TBD)