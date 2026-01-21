# LamenessCatcherAI
Following up CowCatcherAI with lamenessCatcherAI, this projects mainly revolves around monitoring the status around lameness. Giving insights and notifications with computervision or AI agents

The following ideas are once discussed in a group 

1) A camera positioned at hoof height, combined with an additional spotlight that automatically turns on when a hoof enters the frame, to improve visibility. This setup could be used to detect abnormalities such as unusual posture, movement defects, or visible issues like Mortellaro. It could also check for bandages or blocks that might otherwise be missed, for example by using computer vision.

To improve image quality further, a simple contraption could be added to spray or clean the hooves before imaging, allowing for a clearer and more reliable camera view. Or even using a thermal camera, for detecting thermal 

The camera could be placed inside the milking robot or near the exit, ideally with a side door just behind it, since the cow always walks out there, ensuring a consistent viewing angle. Another option would be to integrate a step into a walkway that the cow must step over; hidden underneath this step would be a camera, providing an excellent view of the hoof while the cow is stepping.

2) From an overhead perspective, using techniques such as segmentation or keypoint detection on the cow, where all detected points are connected and the movement patterns between them are tracked relative to each other. These motion patterns would be recorded over time.

If the farmer manually indicates that a cow is lame, those recorded movement patterns can be labeled as incorrect or abnormal. This information could then be processed so the system learns that when keypoints or segmentation masks behave in a certain way, it is likely indicative of lameness.

This would involve training a custom AI agent. During hoof trimming, cows that were walking poorly can be explicitly labeled as “bad” or “lame” and researched further, while healthy cows are labeled accordingly. By combining both healthy and unhealthy examples, a strong AI model can be trained to reliably distinguish between normal and lame movement.

3) In the future, this could evolve into a local VLM (Vision-Language Model) AI that truly understands visual input and can classify movement as “lame walking” or “normal walking” on its own.

4) One challenge is identification: detecting which cow is currently inside the robot or exiting it. This could be done by reading data from the local robot API, by reading the cow number directly from the computer screen using screen-reading software (which is not very complicated), or by using systems such as Triton to read the transponder data.

5) Alternatively, a thermal camera could be used to detect temperature differences and heat patterns in the hooves and lower legs. These thermal signatures might reveal inflammation, infections, or early-stage issues before they become visible to the naked eye.

Potentially unusual or unexpected correlations could also be explored, such as specific heat distributions combined with certain movement patterns that, when analyzed together, may indicate developing lameness or other hoof-related problems. Even correlations that initially seem unlikely could prove valuable once enough data is collected and analyzed.
