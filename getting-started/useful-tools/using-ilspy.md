---
description: How to see decompiled code.
---

# Using IlSpy

## Downloading IlSpy

{% embed url="https://github.com/icsharpcode/ILSpy/releases" %}

Go to the above link here, go to the latest release, and install one of the "<mark style="color:blue;">ILSpy\_Installer\_</mark>" files in whatever format you wish.&#x20;

<figure><img src="../../.gitbook/assets/image (3).png" alt=""><figcaption><p>One of the highlighted ones. .msi is a "Microsoft Installer" file. Or if you understand the difference between any of these just do what you want.</p></figcaption></figure>

Extract the zip or run the installer depending on what you downloaded. Find the extracted files and run the exe.

If you get an error that's along the lines of "Target Network not found",  head to the [.NET website](https://dotnet.microsoft.com/en-us/) and install the framework required.

## Using IlSpy

You should be met with a screen like below when opening the program:

<figure><img src="../../.gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>

Navigate to wherever your Gungeon files are stored, and head to&#x20;

<mark style="color:yellow;">**Enter the Gungeon\EtG\_Data\Managed\Assembly-CSharp.dll**</mark>

and then drag the dll onto the pane on the left to open the file.

<figure><img src="../../.gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure>

Classes appear on the left organized by namespace. Search by clicking the Magnifying glass int he tool bar (or <mark style="color:purple;">**Ctrl + Shift + F**</mark>). In the search pane you can search for specific kind of items (e.g. Class, Method, etc) using the "Search For" filter:

<figure><img src="../../.gitbook/assets/image (7).png" alt=""><figcaption></figcaption></figure>

To navigate to a definition click the name of the method or field in the code window.

To find where something is used in the code, right click and select "<mark style="color:orange;">**Analyze**</mark>":

<figure><img src="../../.gitbook/assets/image (8).png" alt=""><figcaption></figcaption></figure>

The Analyzer pane will show various options such as Used By, Referenced By, Read By etc. depending on the kind of thing (<mark style="color:blue;">**Class**</mark>, <mark style="color:yellow;">**Method**</mark>, **Field**):

<figure><img src="../../.gitbook/assets/image (9).png" alt=""><figcaption></figcaption></figure>
