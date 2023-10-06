Welcome to the IAMIP2 wiki!

# How to download the output of the IAMIP2 projection runs

If you are an NCI user, the dataset is available at `/g/data/ks32/CLEX_Data/ACCESS-OM2_IAMIP2_historical/v1-0/`.

If you are not an NCI user, you can download the dataset using `wget`. Below is an example for the historical run (modified from [this method](https://github.com/hakaseh/prep_iamip2_forcing/wiki#how-to-download-the-atmospheric-forcing-dataset-for-the-iamip2-projection-runs); see the link for detail):
 
`wget -nc -r -l3  -e robots=off -A.nc  https://dapds00.nci.org.au/thredds/catalog/ks32/CLEX_Data/ACCESS-OM2_IAMIP2_historical/v1-0/catalog.html`
 
Apart from stopping at the v1-0 folder, I’m also changing the -l flag from 2 to 3 that’s how deep into the directory tree you need to download.
 
-r  - recursive
-nc stands for no-clobbering used in conjunction with -r will avoid existing files to be overwritten, 
-l2 or -l3 is the maximum level of  recursion , if you don’t use it, it will still download the files you want first, but it will scan the entire catalogue for some weird reason and you might end up with a huge amount of files you don’t want
-e robots=off to disable robots
-A.nc will download only “.nc” files