# Import Pushbroom/Linescanner Images

1. Select `USGS Tools > Imports > Import Pushbroom`.

	![](media/image39.png)
	
2. From the USGS Import Pushbroom window, if the project listed is your current project confirm the Project by clicking the `Project File` checkbox. Otherwise press `Project File…` to bring up the `Project_Selection` window, select the current project, and press `OK`.
	![](media/image40.png) ![](media/image41.png)
	
3. Press `Image Path…` and navigate to the project’s `E:\\IMAGES/<ProjectName>/ISIS` folder. Then press `OK`.
>Note: The ISIS folder MUST contain the `<image>_keyword.lis` and `<image>`.raw files.

	![](media/image42.png)
	
4. Either select Individually the images required for the project or use the `Select All` button to import all the images in the list.
	
	![](media/image43.png)
	
5. Press `Execute`, and the utility will populate then execute program `import_pushbroom` to build the required images and project support files.
	> Note: This utility expects that the image name and the keywords file are in agreement with each other, with `_keyword` appended to the base file name. For example, An Image file named `Image_123.raw` should have an associated keywords file of `Image_123_keyword.lis`.
	
	If your import fails then please verify that the naming convention is correct.
	
6. Close the Command Prompt Window when import is complete for all images selected.