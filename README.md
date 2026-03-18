The dome rotation procedure which I have made is simple. Following are the steps to make it possible:

<img width="736" height="479" alt="Screenshot 2026-03-18 081609" src="https://github.com/user-attachments/assets/ce3cd419-cb65-490c-878b-e553cb74d7c2" />

1. We will divide dome in 2 equal halves of 180°, so our range is [-180°,0°]U[0°,180°].
	
2. But we know that a circle is of  360° so if we want our value in the above range, we will do work on values out of the range that     is to normalize the angles.
	
3. If angle > 180° we will define it as angle - 360° ; Example: If our angle is 190° so in order to bring it our range, we will do       190° - 360° = -170° which is now in our range [-180°, 0°].
   
4. If angle < 180° we will define it as angle + 360°; Example: If our angle is -200° so in order to bring in our range, we will do      -200° + 360° = 160° which is now in our range [0°,180°].
   
5. Now once we get the values in the range we need to work on how to define shortest distance for dome rotation. Initially angle         ϴ_current is 0° and we will normalize our angle if it is out of range and then dome will rotate to ϴ_target. 
	
6. Now for direction in which dome will rotate is defined by: ∆ϴ =  ϴ_target – ϴ_current.

7. If ∆ϴ  < 0° dome will rotate clockwise. Example: If ϴ_target = -30° and ϴ_current = 0° so ∆ϴ = -30° - 0° = -30°. This value is <0°    so dome will rotate clockwise by 30°.
	
8. If ∆ϴ > 0° dome will rotate anti-clockwise. Example:  If ϴ_target = 50° and ϴ_current = -30° so ∆ϴ = 50° - (-30°) = 80°. This         value is >0° so dome will rotate anti-clockwise by 80°.

