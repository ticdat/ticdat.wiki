[Enframe](https://opexanalytics.com/enframe/) 3.0 supports ticdat. The ticdat example .py files can be uploaded directly to Enframe via the "new application button". From here, you select the Ticdat upload option. (See below).

![ticdat on enframe](https://user-images.githubusercontent.com/5625059/71773551-bd989900-2f13-11ea-925d-5ef644ae7ec4.png)

If your app is small enough to be a single .py file, then the workflow here is pretty simple.

1. Build a .py file that works well against data in .csv/Excel format. 
1. Upload the .py file via the second choice in the image above.
1. Upload your data into the new, empty, scenario created by the launched app.

If your app is misbehaving online, then debugging it should be easy. Download the data into .csv format, and then debug it offline using PyCharm or whatever debugging tools you prefer.

If your app is too big to be a single file, then we recommend you build a package instead. See [here](Enframe-package-support) for more details.

Note that the Ticdat upload functionality assumes you are obeying ticdat naming convention [best practices](ticdat-naming-conventions). Failure to do so might result in ugly field and table names for your app.  

Note that the Ticdat upload and Scripts/.CSV upload methods are not inconsistent with each other. If the functionality available through Ticdat upload is insufficient to your needs, you can download the app, edit the auto-generated files as needed, and then re-upload it as a Scripts/.CSV directory. Notes on that are [here](Enframe-ticdat-to-scripts).

Also note that there are advanced techniques for configuring the Enframe GUI to your `ticdat` file or package. These involve adding attributes that Enframe can look for upon upload. As of now, the documentation of this functionality is internal, please refer to [ticdat support](mailto:peter.cacioppi@opexanalytics.com) for more information.