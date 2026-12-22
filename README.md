# HandModelling3D

### Steps - Core
1. Find public datasets I can use for head mounted footage. We will start without IMU data. We are looking for videos of humans performing simple tasks like picking up different types of objects
2. Find an appropriate algorithm to turn this into a dynamic 3d hand trajectory
3. Learn how to handle occlusions without addtional data (some kind of kalman filter combined with visible wrist positioning)
4. Evaluate our estimation with occlusions using ground truth evidence from a seperate camera source (there should be datasets which have 2 or more camera angles

### Steps - Extension
5. Create a simulated robot environment with a gripper arm, a tabletop, and various objects that we can spawn
6. Create a mapping between our 3d hand trajectories and robot actions
7. Create a policy where the robots can learn actions based on their inputs. The sole task will be to pick up the item in front of them
8. Attach a VLA so that I can instruct the robot to do tasks through a chat window
