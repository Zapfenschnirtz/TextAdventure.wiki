### Create Activity and registering it in the AndroidManifest.xml
- choose a NAME for your new activity. naming convention: activityWorldSubworldPicture (e.q. activityIceworldSnowvillageElder)
- make a copy of BlankActivity (same folder) and give it your chosen NAME in the process
- open manifests/AndroidManifest.xml and insert 
`<activity android:name=".NAME" android:label="NAME" android:theme="@style/AppTheme"> </activity>`
(replace NAME with your chosen NAME)

### Implement image in your activity
- copy an image file of your choosing into the drawable folder. naming convention: imageWorldSubworldPicture
- open your activity and change `image_world_subworld_picture` to the name of your image. You'll find it in the line:  `image.setImageDrawable(getResources().getDrawable(R.drawable.image_world_subworld_picture));` 
### Tell a story
- open the values/stories.xml file
- make a copy of any line
- change the name of your new string. naming convention: storyWorldSubworldPicture
- change the content of your string by writing a story
- open your activity and change `storyWorldSubworldPicture` to the name of your newly created string. You'll find it in the line: `textViewStory.setText(getResources().getString(R.string.storyWorldSubworldPicture));`
### Create options to choose from
- open the values/options.xml file
- make a copy of any line
- change the name of your new string. naming convention: option$GotoWorldSubworldPicture $ stands for 1,2,3 or 4 (e.g. option3IceworldSnowvillageElder)
- change the content of your string by writing an option
- open your activity and change `optionGotoWorldSubworldPicture` to the name of your newly created string. You'll find it in the line: `buttonOption1.setText(getResources().getString(R.string.optionGotoWorldSubworldPicture));`
- open your activity and change `MainActivity` to the name of your activity (activityWorldSubworldPicture see above). You'll find it in the line `startActivity(new Intent(MainActivity.this, BlankActivity.class)`
- in the same line change `BlankActivity` to the activity the option leads to
- redo previous steps for options 2,3 and 4
