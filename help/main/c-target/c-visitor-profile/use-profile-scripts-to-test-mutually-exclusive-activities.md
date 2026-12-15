---
keywords: Profile script;profile script attributes;mutually exclusive activities
description: Learn how to use profile attributes to set up tests in Adobe [!DNL Target] that compare multiple activities but do not let the same visitors participate in each activity.
title: Can I Use Profile Scripts to Test Mutually Exclusive Activities?
feature: Audiences
role: User, Developer
level: Intermediate, Experienced
exl-id: b0b23887-3339-411e-9f5c-64f9d1ba778c
TQID: https://experienceleague.adobe.com/9BA1U7UXUyrBWjUohZpXj-v-O-DepEISMFgkaDnVuPU
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
---
# Use profile scripts to test mutually exclusive activities {#mutually-exclusive-activities}

>[!BEGINSHADEBOX]

**On this page:** Learn how to use profile attributes in [!DNL Adobe Target] to set up tests that compare two or more activities without letting the same visitors participate in each activity.

>[!ENDSHADEBOX]

Testing mutually exclusive activities prevents a visitor in one activity from affecting the test results for the other activities. When a visitor participates in multiple activities, it can be difficult to determine whether positive or negative lift resulted from the experience of the visitor with one activity, or whether interactions between multiple activities affected the results of one or more of the activities.

For example, two areas of an ecommerce system can be tested: making the "Add to Cart" button red instead of blue, and a new checkout process that reduces the number of steps from five to two. If both activities have the same success event (a completed purchase), it can be difficult to determine whether the red button improves conversions, or whether those same conversions were also increased because of the improved checkout process. By separating the tests into mutually exclusive activities, each change can be tested independently.

## Before you begin {#before-you-begin}

Keep the following information in mind when using these profile scripts:

* The profile script must run before the activity launches, and the script must remain unchanged for the duration of the activity.
* This technique reduces the amount of traffic in the activity, which might require the activity to run longer. Account for this fact when estimating the duration of the activity.

## Set up two activities {#two-activities}

Set up two activities that each see a different group of visitors, so that no visitor participates in both activities.

1. To sort visitors into groups that each see a different activity, create a profile attribute. A profile attribute can sort a visitor into one of two or more groups. To set up a profile attribute called "twogroups," create the following script:

   ```javascript
   if (!user.get('twogroups')) { 
       var ran_number = Math.floor(Math.random() * 100); 
       if (ran_number <= 49) { 
           return 'GroupA'; 
       } else { 
           return 'GroupB'; 
       } 
   }
   ```

   The following lines of the script determine the group of the visitor:

   | Line | What it does |
   | --- | --- |
   | `if (!user.get('twogroups'))` | Determines whether the *twogroups* profile attribute is set for the current visitor. If the attribute is already set, no further action is required. |
   | `var ran_number=Math.floor(Math.random() *100)` | Declares a new variable called ran_number, sets its value to a random decimal between 0 and 1, then multiplies it by 100 and rounds it down to create a range of 100 (0-100). This range is useful for specifying a percentage of visitors who see the activity. |
   | `if (ran_number <= 49)` | Begins a routine that determines which group the visitor belongs to. If the number returned is 0-49, the visitor is assigned to GroupA. If the number is 50-100, the visitor is assigned to GroupB. The group determines which activity the visitor sees. |

1. After creating the profile attribute, set up the first activity to target the desired population by requiring that the user profile parameter `user.twogroups` matches the value specified for GroupA.

   >[!NOTE]
   >
   >Choose an mbox early on the page. This code determines whether a visitor experiences the activity. As long as an mbox is encountered first by the browser, it can be used to set this value.

1. Set up the second activity so that the user profile parameter `user.twogroups` matches the value specified for GroupB.

## Set up three or more activities {#three-or-more}

Setting up three or more mutually exclusive activities is similar to setting up two, but the profile attribute JavaScript must be changed to create a separate group for each activity and determine who sees each one. The random number generation is different, depending on whether an odd or even number of groups is created.

For example, to create four groups, use the following JavaScript:

```javascript
if (!user.get('fourgroups')) { 
    var ran_number = Math.floor(Math.random() * 100); 
    if (ran_number <= 24) { 
        return 'GroupA'; 
    } else if (ran_number <= 49) { 
        return 'GroupB'; 
    } else if (ran_number <= 74) { 
        return 'GroupC'; 
    } else { 
        return 'GroupD'; 
    } 
}
```

In this example, the math used to generate the random number that assigns a visitor to a group is the same as it is with only two groups. A random decimal is generated, then rounded down to create an integer.

### Use an odd number of groups {#odd-groups}

If an odd number of groups, or any number that 100 does not divide evenly into, is created, do not round the decimal down to an integer. Not rounding the decimal makes it possible to specify non-integer ranges. To do this, change the following line:

| | Line |
| --- | --- |
| Replace | `var ran_number=Math.floor(Math.random()*100);` |
| With | `var ran_number=Math.random()*100;` |

For example, to place visitors in three equal groups, use the following code:

```javascript
if (!user.get('threegroups')) { 
    var ran_number = Math.random() * 100; 
    if (ran_number <= 32.33) { 
        return 'GroupA'; 
    } else if (ran_number <= 65.66) { 
        return 'GroupB'; 
    } else { 
        return 'GroupC'; 
    } 
}
```

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-use-profile-scripts-to-test-mutually-exclusive-activities.md}}
