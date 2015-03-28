# Creating a segue to a ViewController in a separate storyboard file

To create a segue to a specific ViewController in a separate storyboard file you need to:

 * set **Storyboard ID** in the ViewController's settings

![](http://mobiletoolkit.org/assets/storyboard-view-controller-id.png)

 * create a new ViewController object in your storyboard file (it does not need any corresponding ViewController class in your sources)
 * create a **Custom** segue from whatever object to the newly created ViewController
   * if you want the push transition then set **Segue Class** to **SNVPushStoryboardSegue**
   * if you want the present modally transition then set **Segue Class** to **SNVPresentModallyStoryboardSegue**
   * set the **Identifier** to conform to the following format: **{VIEW_CONTROLLER_STORYBOARD_ID}@{STORYBOARD_NAME}**, e.g. *LoginVC@Account*

   ![](http://mobiletoolkit.org/assets/storyboard-segue-identifier.png)

   * you can also create a segue to an initial view controller 

   ![](http://mobiletoolkit.org/assets/storyboard-initial-view-controller.png)

   then set the segue **Identifier** with just the storyboard name, e.g. *Account*

   ![](http://mobiletoolkit.org/assets/storyboard-segue-identifier-initial-view-controller.png)