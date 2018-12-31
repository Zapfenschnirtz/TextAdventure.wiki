Welcome to the TextAdventure wiki!

/* HOWTO create a GameScreen:
 *
 * Create Activity and registering ine the AndroidManifest.xml
 * - make a copy BlankActivity.xml (same folder). naming convention: activityWorldSubworldPicture
 * - goto manifests/AndroidManifest.xml and insert

 <activity
    android:name=".BlankActivity"
    android:label="BlankActivity"
    android:parentActivityName=".MainActivity"
    android:theme="@style/AppTheme">
 </activity>

 * - replace BlankActivity with your activity name (activityWorldSubworldPicture)
 * - set parent activity in the line (android:parentActivityName=".MainActivity")
 * Implement image
 * - copy image to drawable folder. naming convention: imageWorldSubworldPicture
 * - change image_world_subworld_picture in line (image.setImageDrawable(getResources().getDrawable(R.drawable.image_world_subworld_picture));) to the name of your image
 * Tell a story
 * - create a new string in the values/stories.xml. naming convention: storyWorldSubworldPicture
 * - change WorldSubworldPicture in line (textViewStory.setText(getResources().getString(R.string.storyWorldSubworldPicture));) to the name of your story string
 * Create options to choose from
 * - create a new string in the values/options.xml. naming convention: optionGotoWorldSubworldPicture
 * - change optionGotoWorldSubworldPicture in line (buttonOption1.setText(getResources().getString(R.string.optionGotoWorldSubworldPicture));) to the name of your option string
 * - change BlankActivity in line (startActivity(new Intent(MainActivity.this, BlankActivity.class)); below  buttonOption1.setOnClickListener() to target activity
 * - redo previous 3 steps for buttonOption2.setText, buttonOption3.setText and buttonOption4.setText
 * */