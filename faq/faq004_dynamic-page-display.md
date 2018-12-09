# How can I dynamically control the display of whole pages?

There are two major ways to do this:

## 1) Using a custom class with onHidingWidget

Download minimal example: [script.py](http://the-experimenter.com/content/alfred/minimal_examples/faq004/script.py)

You can define a custom class in Section 3 that works as a switch. The trick is to define the method `onHidingWidget`, which contains code that gets run when the page is closed. Depending on previous answers, you can use this method to append customized compositions of the rest of the experiment. This flowchart illustrates the process:

![Custom Class Flowchart](http://www.the-experimenter.com/content/alfred/img/faq004-customclass-diagram.png)


This is a what the Sections 3 and 4 of your `scipt.py` would look like when you use this solution.
```python
#################################
### Section 3: Custom classes ###
#################################

class StartQuestion(CompositeQuestion):

    # Define dynamic actions on closing of the page
    def onHidingWidget(self):

        mainQG = SegmentedQG()  # Define an empty segmented question group

        # Extract data from Page 1, Element p1_mc
        # Note that Page 1 is defined below in Section 4 using the StartQuestion class defined here
        condition = self._experiment.dataManager.findExperimentDataByUid('page1')['p1_mc']

        # Define Page 2
        p2 = CompositeQuestion(title=u"Page 2")
        p2_text = TextElement("You chose option 1.")
        p2.addElements(p2_text)

        # Define Page 3
        p3 = CompositeQuestion(title=u"Page 3")
        p3_text = TextElement("This is page 3. If you see this right after the Hello World page, you chose option 2. Page 2 is not displayed in this condition.")
        p3.addElements(p3_text)

        # If condition is "1", append both Page 2 and 3 to the mainQG question group
        if condition == 1:
            mainQG.appendItems(p2, p3)

        # If condition is "2", append only Page 3 to the mainQG question group
        if condition == 2:
            mainQG.appendItems(p3)

        # Add the mainQG question group to the running experiment
        self._experiment.questionController.appendItems(mainQG)




########################################
### Section 4: Experiment generation ###
########################################

class Script(object):
    def generate_experiment(self):
        exp = Experiment('web', expName, expVersion)

        # --- PAGE 1 --- #
        # Use the StartQuestion class defined above in Section 3 to create a page
        p1 = StartQuestion(title=u"Hello World", uid="page1")

        # Define and add elements to the page as usual
        p1_text = TextElement("This is a minimal example.")

        p1_mc = SingleChoiceElement(u"Pick one option.",
                                    itemLabels=["Option 1", "Option 2"],
                                    name="p1_mc",
                                    forceInput=True)    # forceInput needs to be true for Alfred to correctly display
                                                        # the "continue" button at the end of the page instead of 
                                                        # "end".

        p1.addElements(p1_text, p1_mc)

        # Define a question group and add Page 1 to it
        start = SegmentedQG()
        start.appendItems(p1)

        # --- EXPERIMENT CONTROLS --- #
        # ------------------------------------------------------------------- #
        exp.questionController.appendItems(start)

        return exp


generate_experiment = Script().generate_experiment

``` 