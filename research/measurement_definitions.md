# Measurements Definitions 
This page will define all the metrics involved in this project. It is important for my code and my calculations

## 1, Elbow Catch Angle
- Mediapipe landmarks: shoulder (12), elbow (14), wrist (16) — right arm
- Math: Dot product(The dot product--> |u||v|cos(angle) || uxvx + uyvy), the inside angle of the elbow. 
- Test: Ran the coordinates of the three points that form a line, result 180 degrees
- Catch frame: Picked by my eyes when the forearm begins to bend and pull water back.
- Conventions: Straight arms = 180 degrees, smaller angle = more bent
- Converting from papers that use flexion(bending a joint) (straight = 0°): flexion = 180 - my angle
- Camera: Side view, better if underwater


## 2, Stroke Rate
- Stroke rate = full arm movement cycle per minute with both hands. One cycle = right arm + left arm.
- Landmark: wrist (15 = left, 16 = right), tracked across frames.
- Finding a cycle: count the frames between two times the same hand enters the water for one cycle.
- Math: cycles per minute = 60 × fps ÷ frames per cycle. Average over several cycles, not just one.
- fps: read from the video with `cv2.CAP_PROP_FPS` 
- Camera: side view, top view, or any other view that includes the motion of the hand.
- Units note: some papers report stroke frequency in Hz (cycles per second), so Hz × 60 = cycles per minute. Also check whether a paper counts one arm or both arms as one stroke (single-arm counts would double the number).
- Pace: stroke rate changes a lot with pace (sprint vs. distance),sprint pace is faster and distance pace is slower, so always record the pace next to the number.
- Test: 45 frames per cycle at 30 fps gives 40 cycles per minute.  program:https://colab.research.google.com/drive/1RgusBphoAbx0oTZMmGaDVgAGTK9i_uyN


## 3, Kick Pattern
-Kick Pattern: Number of kicks done per stroke cycle (Full arm rotation for both hands).             -One Kick = one downward kick by either leg. Count both legs together                                 -Landmarks: Ankles( 27 = left.  28 = right). Y value becomes greaters as the leg goes down. Count the lowest point(Greatest y value), following by a rise. That is one kick                            -Math: Count the total amount of times both feet reaches its lowest point(bigger y value) between one cycle.                                                                                           -Camera: Side view only.     
-Units: Kicks/cycle.     
-Common patters: 2, 4 , or 6 kicks/cycle.  

## 4, Hand Entry Angle
- Hand entry angle can mean elbow angle at entry or forearm entry angle to the water. In this project, hand entry angle is the elbow angle when the hand starts to enter the water.
- Landmarks: Elbow(14 or 13), wrist(16 or 15), shoulder(12 or 11)
- Entry Frame: The frame where the wrist goes below the eye (picked by eye for now).
- Converting from papers that use flexion( Straight = 0): Flexion = 180- my angle.
- Math: Dot product from the catch angle.
- Camera: Side view. Half submerged.

## Body roll
Not defined yet.

## Idea: 
-Ideally I would like to program a detector that uses mediapipe to track the coordinates of the body parts. When a body part triggers a specific requirement like the hand enters the water at coordinate (0,0), the detector will record it and use it for data analysis.This is more accurate than the human eye.
