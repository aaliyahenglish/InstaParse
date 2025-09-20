# Lab 2 - *Insta-Parse PART 1*

Submitted by: **Aaliyah English**

**Insta Parse** is an app that ... This lab is the first part of a two-part lab which clones some of the main functionalities of Instagram and applies some aspects of the BeReal app to help prep for the unit project. Users will be able to sign up and login to Instaparse where they can select photos from their photo album to post to their feed. All user authentication and data for your app will be saved and accessed via a remote custom Parse backend server. 

Time spent: **4** hours spent in total

## Required Features

The following **required** functionality is completed:

☑️ Users can sign up to create a new account

☑️ Users can log in after creating an account.

☑️ Users are able to log out

☑️ Users are able to persist their login credentials on multiple app launches

☑️ Users can create a Post by choosing an existing photo from their photos library and uploading it with a caption to the server.

☑️ Users can view posts they've created in their feed	
 

## Video Walkthrough

## Step 0: Set up your project
![lab2step0-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/cadf1f1c-2260-4981-a6b7-83e62eb26966)

☑️ Download the Instaparse Pt 1 - starter project here:  lab_2.zip.

☑️ Build and run the project. 


## Step 1: Set up your project
![lab2step11-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/2cb5cf3c-007d-4448-a31b-668fa6eb36f5)




## Step 2: Parse User - Log in
![lab2step2-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/0320b0f8-2ddf-42b6-9b21-7254dd3860bc)

☑️ Open up the SignUpViewController file, and you'll find it's pretty straightforward with an outlet for each text field and an action for the "Sign Up" button.

☑️ At the top of the file import ParseSwift

☑️ Locate the onSignUpTapped(_:) method. This method is hooked up to the "Sign Up" button via an Action and thus will execute any time the "Sign Up" button is tapped



## Step 3: Parse User - Log out
![lab2step3-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/0b295c05-be37-4d7c-a9b3-d230e17ba43b)

☑️ Open the LoginViewController file and you'll see pretty much the exact same setup as the Sign Up screen; outlets for each text field and an action from the "Log in" button that triggers the onLoginTapped(_:) method.

☑️ Use the logIn(username:password:completion) method (another super power of ParseUser), passing in the text for username and password (which has already been unwrapped and checked for empty). Next, check for errors or success in the completion, show an alert for any errors, and if success, post a login notification to trigger the login navigation.



## Step 4: Parse User - Persisted Log in
![lab2step4-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/f7974cfa-8c64-4651-aaff-574f7fe5c1f0)

☑️ In the SceneDelegate file, locate the scene(_:willConnectTo:option:) method (the one where we setup the notification observation). 

## Step 5: Pick an image from photo library
![lab2step5part1-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/563ef3ea-f7fe-452a-842b-b414da47383d)

☑️ Open the PostViewController and import the PhotosUI at the top of the file. This will import the framework needed to access the image picker. 

☑️ Next, locate the onPickedImageTapped(_:) method. This method is called when a user taps the "photo" icon button in the nav bar of the PostViewController with the intention of picking an image to post. We'll start by creating and presenting a PHPickerViewController.

☑️ At this point you're probably seeing a compiler error pointing to where we assigned the delegate which says Cannot assign value of type 'PostViewController' to type '(any PHPickerViewControllerDelegate)?', which means we need to conform our PostViewController to the PHPickerViewControllerDelegate protocol. I like to do the protocol conformance in an extension just for organizational purposes.


## Step 6: Compose and save Post
![lab2step6-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/f3e3204d-2035-47c6-a746-f48387b73bd9)

☑️ Open the Post file in the Models group and import ParseSwift near the top.

☑️ Using the Parse Object example from the Parse Swift docs, create a new Post struct that conforms to ParseObject. It will need additional custom properties to store a caption, a reference to the user that created the post, and an image. However, ParseObject doesn't support directly setting a UIImage as a property. Instead, we'll utilize the ParseFile type which can store a Data object, we'll create from our image.

☑️ Go to the PostViewController and locate the onShareTapped method. This method is called when the user taps the "Share" button in the nav bar. Creating and saving a post is pretty much the same process we used when testing to make sure our sdk and server were configured correctly. The main difference here is that we need to save the image picked by the user, so there are a couple things to consider.

## Step 7: Fetch Posts
![lab2step7-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/945bb6bc-8995-4b8b-b230-7b546c057d8f)

☑️ Open the FeedViewController and import ParseSwift

☑️ Locate the queryPosts() method. This method is called on the FeedViewController's viewWillAppear(_:) method in order to refresh the feed on initial load and subsequent returns from making a Post. Do the following inside the queryPosts() method in order to fetch posts form your parse server:

☑️ Next, we need to configure all the properties on the PostCell with the passed in Post. Open up the PostCell and locate the configure(with:) method. This method is called in the table view's tableView(_:cellForRowAt:) method, passing in the related Post for the given cell being configured. Do the following inside the configure(with:) method:

☑️ In the PostCell, locate the prepareForReuse() method and the following to reset the cell's image view and cancel any outstanding image requests.

## End Product
https://github.com/user-attachments/assets/4b4ff7a0-e488-4ac9-8d3c-5f9c493d0a1c



## License

    Copyright [2025] [Aaliyah English]

    Licensed under the Apache License, Version 2.0 (the "License");
    you may not use this file except in compliance with the License.
    You may obtain a copy of the License at

        http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.
