To setup the LOD Optimiser tool, you need to ensure you have `Use Static Mesh Min LODPer Quality Levels` enabled, like so:

![image](https://github.com/user-attachments/assets/ff6c0722-b079-4079-aa36-7ee3da9ab83e)

You can also enable the ones below if you wish, like so:

![image](https://github.com/user-attachments/assets/ac1cb95f-b271-4652-96d4-8f884070a53b)

**_NOTE: The tool will still work without, however, you will never see the effects in-game without this ticked._**

Next, make sure the models you're going to be using have LODs. You can do this by opening up the model and seeing the `Number of LODs` on the right under `LOD Settings`.

![image](https://github.com/user-attachments/assets/1afe249d-5fbd-4d44-b5cc-f6788d5fe7db)

***

### OPTIONAL

If you didn't import any LODs with your models, you can make some! They won't be the best looking LODs you've seen, but it works. If you wish to do so, increase the `Number of LODs` to whatever you desire. Then use the LOD Picker to select the LOD you wish to change and then use the Reduction Settings to change the percentage of triangles your model should have for that LOD.

![image](https://github.com/user-attachments/assets/ee49d590-3ea0-48c7-917d-b29711eaef7e)


***

Now you're ready to go! The LOD optimiser tool will naturally limit the min LOD level it will set on a model to the max amount of LODs that model has, so you never need to worry about it going overboard or selecting a few at a time just to get the max LOD right. 
