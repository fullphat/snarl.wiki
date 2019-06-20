
## Applies To

* Snarl 5.1

## Prerequisites

* Snarl installed and running

## Steps

1. Launch the Snarl Management Console
1. Click the **Receivers** item
1. Click the **Add** button
1. In the **Edit Receiver** page, enter a suitable name for the receiver and select the protocol you want to use
1. Click **Save**.  The **Edit Receiver** page will reload, this time with more options available
1. Leave the options as they are and click **Save**
1. Back in the **Receivers** page, locate the receiver you just created, and click **Enable**

You should now be able to send notifications to the receiver you created.

## Example

Follow the steps above, selecting **SNP 3.1** as the protocol to use.

Once all the steps above have been completed:

1. Launch a Command Prompt
1. Navigate to the Snarl executable folder
1. Navigate to the **\tools\snpSend** folder
1. Enter the following in the Command Prompt window:

`snpsend . 31000 -N -t Testing`

You should see a notification appear with the title set to **Testing**

![Testing](https://fullphat.net/docs/tutorial/Tutorial-Testing1.png)






