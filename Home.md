(NOTE) Copied from another project as a starting point. So some parts of this document will not make sense yet.

Welcome to the Nucleo_G071RB_GNSS_12_Click wiki!

This project shows how to receive data from a NEO-M8N module in UART interrupt mode into a ring buffer. The NEO-M8N is connected to UART1 port and the VCP is connected to LPUART1. Whatever message is received from the NEO-M8N is relayed to the VCP. You can send a command over VCP to have the GNSS data send data from UART1 to LPUART1 in **1 for 1 format**, or parsed into **human readable format**. The human readable format shows how you would extract the arguments from the GNSS string.

### Hardware
* [ST NUCLEO-G431RB](https://amzn.to/3R5dlr4)
* [Mikroe GNSS 12 Click](https://www.mikroe.com/gnss-12-click) with [External GPS antenna](https://amzn.to/3VmEoki)
* [Arduino UNO click shield](https://www.mikroe.com/arduino-uno-click-shield)
### Software
* [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)
* [Docklight](https://docklight.de/)
### NUCLEO-G431RB and Arduino Click Shield
* You can plug in the **Arduino Click shield** onto the **NUCLEO-G431RB**.
* Connect the **GNSS 12 Click** to either socket of the **Arduino Click Shield**.

### Start STM32CubeIDE program
1. Start a new project by selecting **File>New>STM32 Project**.
2. Select the **Board Selector** tab.
3. In the **Commercial Part Number** text box, type in **G431RB**
4. In the right hand side, select the row showing the STM32G431RB, then click the **Next** button.
5. Type in a name for the new project and click finish.
6. A pop-up window will ask if you'd like to **Initialize all peripherals with their default Mode?**, click **Yes**
7. Under Connectivity...
 > 1. select **LPUART1**
> 2. Under **Mode**, select **Asynchronous**
> 3. Enable **NVIC**

![lphuart1](https://github.com/karlyamashita/Nucleo_G431RB_GNSS_12_Click/assets/344712/2c5d415f-8d91-4cc1-a557-01044012b520)

8. Repeat the same 3 steps but for **USART1**
9. Select **File>Save All**
10. Select **Project>Generate Code**

# Clone or download the zip file of this project.
1. Copy the files shown here with red arrows to your project tree. 

![ProjectTree_GNSS](https://github.com/karlyamashita/Nucleo_G431RB_GNSS_12_Click/assets/344712/d04582ad-5123-4422-a5a7-c3dfdd3ed8cc)

2. In **main.c** file, in the main function, type in **PollingInit();** and **PollingRoutine();** like so
```c
  /* USER CODE BEGIN WHILE */
  PollingInit();
  while (1)
  {
	  PollingRoutine();
    /* USER CODE END WHILE */

    /* USER CODE BEGIN 3 */
  }
```

3. In **stm32g4xx_it.c** file at **Private variables**, type in **extern TimerCallbackStruct timerCallback;**
4. Farther down the file in void **SysTick_Handler(void)**, type in **TimerCallbackTick(&timerCallback);**


```c
/* Private variables ---------------------------------------------------------*/
/* USER CODE BEGIN PV */
extern TimerCallbackStruct timerCallback;
/* USER CODE END PV */



void SysTick_Handler(void)
{
  /* USER CODE BEGIN SysTick_IRQn 0 */

  /* USER CODE END SysTick_IRQn 0 */
  HAL_IncTick();
  /* USER CODE BEGIN SysTick_IRQn 1 */
  TimerCallbackTick(&timerCallback);
  /* USER CODE END SysTick_IRQn 1 */
}
```
5. In **main.h** file, add the following includes
```c
/* Private includes ----------------------------------------------------------*/
/* USER CODE BEGIN Includes */
#include <stdint.h>
#include <stdio.h>
#include <stdbool.h>
#include <string.h>
#include <stdlib.h>
#include <math.h>
#include <errno.h>
#include <ctype.h>
#define Nop() asm(" NOP ")

#include "RingBuffer.h"
#include "UartCharBuffer.h"
#include "UART_Handler_STM32.h"
#include "NotifyUser.h"
#include "TimerCallback.h"
#include "NMEA_Handler.h"
#include "StringManip.h"
#include "PollingRoutine.h"
/* USER CODE END Includes */
```

### Build the project
1. At this point you should be able to build the project, **Project>Build All** (Ctrl+B)
2. Select Run>Run to program the NUCLEO-G431RB board. If successful, the LED on the NUCLEO-G431RB should be blinking once a second.

### Start Docklight
1. Select **Tools>Project Settings**
2. Under Communication tab, select the COM port for the NUCLEO-G431RB. It should have a name like **STMicroelectronics STLink Virtual COM port**. The default COM port settings should match the image. Click **OK** to exit.

![docklight port selection](https://github.com/karlyamashita/Nucleo_G431RB_GNSS_12_Click/assets/344712/5f8787cf-161e-4dba-98e8-fb3907060604)

3. Click the **Run** button in Docklight. You should start seeing messages from the NEO-M8N similar to the image shown below. Your messages may differ depending if you have a lock on satellites and location. Be sure your GPS Antenna is in line of site to the sky or very close to a window. If you're indoors testing, an [External GPS antenna](https://amzn.to/3VmEoki) should be used (to help improve connecting to satellites) which can plug into the **GNSS 12 Click** board. If you're not in line of site of the sky, it can take 5-10 minutes or even longer to start seeing useful data.

This is what it can look like when the NEO-M8N starts seeing satellites.

![gps](https://github.com/karlyamashita/Nucleo_G431RB_GNSS_12_Click/assets/344712/11049b88-a518-4672-ae5c-bab38056723c)

This is what it may look like when first powering up the NEO-M8N

![image](https://github.com/karlyamashita/Nucleo_G431RB_GNSS_12_Click/assets/344712/42fe54c0-d37b-4166-855c-818c3c0a2674)


### Receiving UART messages from the NEO-M8N
1. When receiving data from the NEO-M8N, for each byte received, the HAL driver will call **HAL_UART_RxCpltCallback**.
2. We test for which UART instance caused the interrupt and call **UART_Rx_IRQ** and pass the UART instance.
3. In **UART_Rx_IRQ**, we call **UART_AddByteToBuffer** to save the byte to the queue.
   * When the **LF** (0x0A) is received, the queue pointer is incremented so that any new messages being received will be saved into the next queue.
   * **UART_EnableRxInterrupt** is called to enable UART interrupt again.
   * We also call **msg->rx.uartIRQ_Callback()**, if a callback function has been initialized. For **lpuart1**, we assigned **LED_Toggle**. So ever time we received a message we will toggle the LED status.

```c
void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart)
{
	if(huart == uart1.huart)
	{
		UART_Rx_IRQ(&uart1);
	}
	else if(huart == lpuart1.huart)
	{
		UART_Rx_IRQ(&lpuart1);
	}
}

void UART_Rx_IRQ(UartBufferStruct *msg)
{
	UART_AddByteToBuffer(msg);
	UART_EnableRxInterrupt(msg);
	if(msg->rx.uartIRQ_Callback != NULL)
	{
		msg->rx.uartIRQ_Callback();
	}
}

void UART_AddByteToBuffer(UartBufferStruct *msg)
{
	if(msg->rx.uartType == UART_ASCII)
	{
		msg->rx.queue[msg->rx.ptr.index_IN].data[msg->rx.bytePtr.index_IN] = msg->rx.irqByte; // save byte to current queue
		RingBuff_Ptr_Input(&msg->rx.bytePtr, msg->rx.byteSize); // increment byte pointer
		if(msg->rx.irqByte == '\n') // check for LF
		{
			msg->rx.queue[msg->rx.ptr.index_IN].data[msg->rx.bytePtr.index_IN] = 0; // add null
			msg->rx.queue[msg->rx.ptr.index_IN].size = msg->rx.bytePtr.index_IN; // save size
			RingBuff_Ptr_Input(&msg->rx.ptr, msg->rx.queueSize); // increment queue index
			RingBuff_Ptr_Reset(&msg->rx.bytePtr); // reset byte pointer
		}
	}
}
```

4. In PollingRoutine() we call **UART_Parse_1** to check for pending messages received.
```c
void PollingRoutine(void)
{
	TimerCallbackCheck(&timerCallback);

	UART_Parse_1(&uart1);
}
```

5. In **UART_Parse_1** we call **UART_RxMessagePending** which will check to see if there is a pending message. If so, it'll pass the address of that indexed buffer to a pointer **msgToParse**. By default, the message in the queue is passed through to the VCP (Docklight). 
6. If you send a message through Docklight `set parse:1`, that will enable a flag to parse the received messages instead of passing the message straight through. For this example we are only parsing 3 messages, **$GNVTG, $GNGLL** and **$GNRMC**

```c
void UART_Parse_1(UartBufferStruct *msg)
{
	UartDataStruct *ptr;
	char str[32] = {0};

	if(UART_RxMessagePending(msg))
	{
		ptr = msg->rx.msgToParse;

		if(ParseMode) // parse data. We're parsing 3 messages here
		{
			if(strncmp((char*)ptr->data, "$GNVTG", strlen("$GNVTG")) == 0)
			{
				NMEA_GNVTG((char*)ptr->data);
			}
			else if(strncmp((char*)ptr->data, "$GNGLL", strlen("$GNGLL")) == 0)
			{
				NMEA_GNGLL((char*)ptr->data);
			}
			else if(strncmp((char*)ptr->data, "$GNRMC", strlen("$GNRMC")) == 0)
			{
				NMEA_GNRMC((char*)ptr->data);
			}
			// user can add more messages to parse
			else // unknown command
			{
				sprintf(str, "%s is not in the list to parse.", strtok((char*)ptr->data, ","));
				NotifyUser(&lpuart1, str, true);
			}
		}
		else // pass through messages from NEO-M8N to VCP
		{
			NotifyUser(&lpuart1, (char*)ptr->data, false);
		}
	}
}
```

### Parsing the NMEA messages
1. This is an example of parsing the **$GNRMC** message we received. 
2. Because there could be some parameters that don't have values, they are blank so there could be multiple sequential commas. Using **strtok** or **strtok_r** does not work correctly. 
3. For example, this message has several commas with no parameters in between. 
```
$GNRMC,232708.00,A,3339.99087,N,11740.42183,W,0.668,,300524,,,A*72
```

4. So we are using a custom function **strtok_f** which will correctly parse message with sequential commas.

```c
int NMEA_GNRMC(char *msg)
{
	char str[UART_TX_BYTE_BUFFER_SIZE] = {0};
	char *nmea = strtok_f(msg, ',');
	char *time = strtok_f(NULL, ',');
	char *status = strtok_f(NULL, ',');
	char *lat = strtok_f(NULL, ',');
	char *ns = strtok_f(NULL, ',');
	char *lon = strtok_f(NULL, ',');
	char *ew = strtok_f(NULL, ',');
	char *spd = strtok_f(NULL, ',');
	char *cog = strtok_f(NULL, ',');
	char *date = strtok_f(NULL, ',');
	//char *mv = strtok_f(NULL, ','); // supported in AD 4.10 and later
	char *mvew = strtok_f(NULL, ',');
	char *posMode = strtok_f(NULL, ',');
	char *navStatus = strtok_f(NULL, '*');

	sprintf(str, "%s = time: %s, status: %s, lat: %s, ns: %s, lon: %s, ew: %s, spd: %s, cog: %s, date: %s, mvew: %s, posMode: %s, navStatus: %s",
						nmea, time, status, lat, ns, lon, ew, spd, cog, date, mvew, posMode, navStatus);

	NotifyUser(&lpuart1, str, true);

	return 0;
}
```

5. Once we parse the message we print each parameter using friendly names which will look something like this when printed in a console

```
$GNRMC = time: 233152.00, status: A, lat: 1020.98809, ns: N, lon: 21123.42759, ew: W, spd: 0.044, cog: , date: 300524, mvew: , posMode: , navStatus: A
``` 

## Using the included Docklight file **STM32_GNSS_12_Click.ptp**
1. Start Docklight and open the **STM32_GNSS_12_Click.ptp** file.
2. Set Docklight UART parameters for **115200, None, 8, 1**
3. Sending the command **set parse:1** will start parsing the raw data. 
4. While parsing, sending the command **set google:1** will output map coordinates. You can copy and paste the coordinates into Google maps which will show the GPS location of the **NEO-M8N** on the map.


You'll see some text similar to this shown below. Copy the coordinates, not including the CR/LF into Google Maps search. Depending on your location, the numbers will be different. You would copy this text to Google Maps search
> 0.-14265 N 0.15090 W <CR><LF>




