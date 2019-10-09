First of all I suggest you download and install K-lite coded pack and use MPC (Media Player Classic) to view the videos.
https://codecguide.com/download_kl.htm

To make a video, since this program does not have automation for this purpose, it is necessary to use an external help program.
In this regard I mainly suggest VirtualDub and a MiorSoft VideoExtractEncode program
https://miorsoft.github.io/Site/VideoExtractEncode.zip

Simplifying, a video is nothing but a sequence of frames displayed at a certain FPS (Frames per Second) plus an audio track.

If you want to make a video, you need to process every single frame with the desired effect.
To do this, the following steps are required:
1) Extracting frames in images (jpg)
2) Processing all the frames (This is done by PhotoModularFX)
3) "Reassembly", (properly Encoding) of the (elaborate) frames into Video.

After this little smattering we begin to make our first video following these steps.

1. Download and unzip "VideoExtractEncode" program. 
2. Run it. (On the left you will find Extact fields and on the Right the Encode fields)
3. Click up left button "Click to Select Video" and Select your source Video.
4. Setup your extraction preferences.
   1. RESIZE - Usually leave it empty. You can specify the size of extracted frames so eg "852x480"
   2. FPS - Frames per second, the number of frames you want to extract per second. (First times try it at 12, You can increase it if you want more fluidic frames transition)
   3. START TIME -  Specify the hours:minutes:seconds of the starting time of extraction. To start from th (HH:MM:SS)
   4. DURATION - How long will be the Video ? Specify here the Video duration. Leave it 00:00:00 for full length. (Note this is NOT the End time)
   5. MP3 Quality -  Put it to 320
   6. Denoise -  Usually is better Off.
5. Click EXTRACT and wait. Once extraction process terminates the Folder containing the extracted frames will be opened. It's location is in VideoExtractEncode\EXTRACTED\"First chars on video name"

Ok, now we will run PhotoModularFX to perform elaboration on extracted frames.

6. Run PhotoModularFX  (and elaborate extracted frames)
   1. Select the resize dimension (usually by Shortest side: 360,480,520,720)
   1. 1. Optionally make test with some single frames.
   2. Choose your project, check "ALL in last folder" to process all folders
   3. load a frame from Extracted ones and click Run to elaboarate all frames. Usually this process takes very long. (you can stop it by unchecking "All in last folder" while running)





