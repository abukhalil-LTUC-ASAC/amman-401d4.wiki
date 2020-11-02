# Some more of that mobile development.
There are few key _knowledge_ points we would need to score before moving on to further development.

## Deployment and updates.
For most app purchases, you will get a flat 70% of the revenue [with some caveats](https://www.mobiloud.com/help/knowledge-base/what-are-apple-and-googles-fees-and-revenue-share-percentage-on-in-app-purchases-and-subscriptions). Now that aside, there are some notes on when to update your app considering that you will have to update at some point or another after the initial release. Starting with **How**:
- OTA: Over-The-Air is a method where apps are directly installed into devices, which is what is possible with react native bundles, just like the web the update is instantaneous, assuming users want that update.
- Store: Both Google and Apple have some sorts of reviewing process to make sure all code is up to standards in terms of security first, then safety second. This makes it take a while longer and might interfere with timing updates such as certain events if not planned carefully.

Lets go through the **When **quickly:
- OTA: Most changes relates to quick patches and bug fixes, as any major change could trigger app withdrawal/trouble with Google and Apple since they have strict policy of reviewing before publishing any big changes. Most changes happen within the `/src` directory are OK.
- Store: Any changes that are major, or touching the native components should be sent through the store anyway. Including updating react-native and applying third party bundles to the project, just to be safe and sure.

With **which** tools? There are a couple to take into consideration, cutting time and energy needed to update apps through these methods:
- OTA Updates = [CodePush](http://microsoft.github.io/code-push/)
- Native Updates = [Fastlane](https://fastlane.tools/)
- Continuous Integration = [Bitrise](https://www.bitrise.io/)/[CircleCI](https://circleci.com/mobile/)

## Follow [`this.checklist`](https://medium.com/the-react-native-log/checklist-to-deploy-react-native-to-production-47157f8f85ed) to start deployment per platform.

## Additional development tips
Some platform specific code might be needed, whether because some features only exists on one platform, or the need to specify the version of that platform, or even a native module check that is platform specific before launching your app. React native has a [platform module](https://reactnative.dev/docs/platform-specific-code) to do some heavy lifting to detect these for you.

## Ever considered server-less [AWS cloud platform](https://aws.amazon.com/mobile/AWS-Amplify-landing-react-native/?trk=sm_a131L000005ixNSQAY&sc_medium=PAC-CSI-P%7CPS-GO%7CNon-Brand%7CDesktop%7CPA%7CMobile%20Services%7CAmplify%7CUS%7CEN%7CText&s_kwcid=AL!4422!3!309006911200!p!!g!!react%20native&ef_id=EAIaIQobChMIssDZv73_3gIVvCCtBh0reA1vEAAYASAAEgKXZvD_BwE:G:s) for your react app?