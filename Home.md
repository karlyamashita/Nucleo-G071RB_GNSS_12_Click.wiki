(NOTE) Copied from another project as a starting point. So some parts of this document will not make sense yet.

Welcome to the Nucleo_G071RB_GNSS_12_Click wiki!

This project shows how to receive data from a NEO-M8N module in UART DMA Idle mode into a queue buffer. The NEO-M8N is connected to USART1 port and the VCP is connected to USART2. By default, whatever message is received from the NEO-M8N is relayed to the VCP. You can send a command to disable passing the NEO-M8N data through. the NEO-M8N will send a handfull of messages when running. For this project we will look for one specific message and extract the arguments needed.

### Hardware
* [ST NUCLEO-G071RB](https://amzn.to/435JS5L)
* [Mikroe GNSS 12 Click](https://www.mikroe.com/gnss-12-click) with [External GPS antenna](https://amzn.to/3VmEoki)
* [Arduino UNO click shield](https://www.mikroe.com/arduino-uno-click-shield)
### Software
* [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)
* [Docklight](https://docklight.de/)
### NUCLEO-G071RB and Arduino Click Shield
* You can plug in the `Arduino Click shield` onto the `NUCLEO-G4071RB`.
* Connect the `GNSS 12 Click` to either socket of the `Arduino Click Shield`.

### Start STM32CubeIDE program
1. Start a new project by selecting **File>New>STM32 Project**.
2. Select the `Board Selector` tab.
3. In the `Commercial Part Number` text box, type in `G071RB`
4. In the right hand side, select the row showing the STM32G071RB, then click the `Next` button.
5. Type in a name for the new project and click finish.
6. A pop-up window will ask if you'd like to `Initialize all peripherals with their default Mode?`, click `Yes`
7. Under Connectivity...
 > 1. select `USART2`
> 2. Under `Mode`, select `Asynchronous`
> 3. Enable `NVIC`

![usart2](https://github.com/karlyamashita/Nucleo_G431RB_GNSS_12_Click/assets/344712/2c5d415f-8d91-4cc1-a557-01044012b520)

8. Repeat the same 3 steps but for `USART1`
9. In Parameter Settings, change the baud rate to `9600 Bits/s` 
10. Select **File>Save All**
11. Select **Project>Generate Code**

# Clone or download the zip file of this project.
1. Copy the files shown here with red arrows to your project tree. 

![ProjectTree_GNSS](https://github.com/karlyamashita/Nucleo_G431RB_GNSS_12_Click/assets/344712/d04582ad-5123-4422-a5a7-c3dfdd3ed8cc)

2. In `main.c` file, in the main function, type in `PollingInit();` and `PollingRoutine();` like so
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

3. In `stm32g0xx_it.c`,  in void `SysTick_Handler(void)`, type in `TimerCallbackTick(&timerCallback);`


```c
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
5. In `main.h` file, add the following includes and externs
```c
/* Private includes ----------------------------------------------------------*/
/* USER CODE BEGIN Includes */
#include <stdio.h>
#include <stdint.h>
#include <stdbool.h>
#include <string.h>
#include <stdlib.h>
#include <math.h>
#include <errno.h>
#include <ctype.h>
#define Nop() asm(" NOP ")

#include "RingBuffer.h"
#include "UART_DMA_Idle_Circular_Drv_STM32.h"
#include "CommandList_Drv.h"
#include "CommandList_Handler.h"
#include "ErrorStatus.h"
#include "IRQ_Handler.h"
#include "NMEA_Handler.h"
#include "StringManip.h"
#include "TimerCallback.h"

#include "PollingRoutine.h"

// HAL
extern UART_HandleTypeDef huart1;
extern UART_HandleTypeDef huart2;

// project
extern UART_DMA_Struct_t uart1_msg;
extern UART_DMA_Struct_t uart2_msg;
extern TimerCallbackStruct timerCallback;

extern const Command_t help;
extern const Command_t gnrmc;
extern const Command_t pass;
extern const Command_t version;
extern const Command_t Command_List[];

/* USER CODE END Includes */
```

### Build the project
1. At this point you should be able to build the project, `Project>Build All` (Ctrl+B)
2. Select Run>Run to program the NUCLEO-G071RB board. If successful, the LED on the NUCLEO-G071RB should be blinking once a second.

### Start Docklight
1. Select **Tools>Project Settings**
2. Under Communication tab, select the COM port for the NUCLEO-G071RB. It should have a name like `STMicroelectronics STLink Virtual COM port`. The default COM port settings should match the image. Click `OK` to exit.

![docklight port selection](https://github.com/karlyamashita/Nucleo_G431RB_GNSS_12_Click/assets/344712/5f8787cf-161e-4dba-98e8-fb3907060604)

3. Click the `Run` button in Docklight. You should start seeing messages from the NEO-M8N similar to the image shown below. Your messages may differ depending if you have a lock on satellites and location. Be sure your GPS Antenna is in line of site to the sky or very close to a window. If you're indoors testing, an [External GPS antenna](https://amzn.to/3VmEoki) should be used (to help improve connecting to satellites) which can plug into the `GNSS 12 Click` board. If you're not in line of site of the sky, it can take 5-10 minutes or even longer to start seeing useful data.

This is what it can look like when the NEO-M8N starts seeing satellites.

![gps](https://github.com/karlyamashita/Nucleo_G431RB_GNSS_12_Click/assets/344712/11049b88-a518-4672-ae5c-bab38056723c)

This is what it may look like when first powering up the NEO-M8N

![image](https://github.com/karlyamashita/Nucleo_G431RB_GNSS_12_Click/assets/344712/42fe54c0-d37b-4166-855c-818c3c0a2674)


### Receiving UART messages from the NEO-M8N
1. When receiving data from the NEO-M8N, the DMA will add the data to a larger circular buffer which will be parsed in the main while loop. The HAL driver will call `HAL_UARTEx_RxEventCallback`.
2. We test for which UART instance caused the interrupt and save the data to `uart1_msg.dma.circularBuffer`.

```c
void HAL_UARTEx_RxEventCallback(UART_HandleTypeDef *huart, uint16_t Size)
{
	int i = 0;
	uint32_t size = 0;

	if(huart == uart1_msg.huart) // NEO-M8N
	{
		size = UART_DMA_GetSize(&uart1_msg, Size);

		for(i = 0; i < size; i++)
		{
			uart1_msg.dma.circularBuffer[uart1_msg.dma.circularPtr.index_IN] = uart1_msg.dma.dma_data[uart1_msg.dma.dmaPtr.index_IN];
			RingBuff_Ptr_Input(&uart1_msg.dma.circularPtr, UART_DMA_CIRCULAR_SIZE);
			RingBuff_Ptr_Input(&uart1_msg.dma.dmaPtr, UART_DMA_BUFFER_SIZE);
		}
	}
	else if(huart == uart2_msg.huart) // command
	{
		size = UART_DMA_GetSize(&uart2_msg, Size);

		for(i = 0; i < size; i++)
		{
			uart2_msg.dma.circularBuffer[uart2_msg.dma.circularPtr.index_IN] = uart2_msg.dma.dma_data[uart2_msg.dma.dmaPtr.index_IN];
			RingBuff_Ptr_Input(&uart2_msg.dma.circularPtr, UART_DMA_CIRCULAR_SIZE);
			RingBuff_Ptr_Input(&uart2_msg.dma.dmaPtr, UART_DMA_BUFFER_SIZE);
		}
	}
}
```

4. In PollingRoutine() we call `UART_DMA_ParseCircularBuffer` to parse the larger circular buffer which will queue each NMEA string.
5. We call `UART1_CheckForNewMessage` which will parse the queued NMEA message.
```c
void PollingRoutine(void)
{
	// Poll the timer callback
	TimerCallbackPoll(&timerCallback);

	// parse the large circular buffer
	UART_DMA_ParseCircularBuffer(&uart1_msg);
	UART_DMA_ParseCircularBuffer(&uart2_msg);

	// check hal status
	UART_DMA_CheckHAL_Status(&uart1_msg);
	UART_DMA_CheckHAL_Status(&uart2_msg);

	// Check for new UART messages
	UART1_CheckForNewMessage(&uart1_msg);
	UART2_CheckForNewMessage(&uart2_msg);
}
```

5. In `UART1_CheckForNewMessage` we call `UART_DMA_RxMsgRdy` which will check to see if there is a pending message. If so, it'll pass the address of that indexed buffer to a pointer `msgToParse`. By default, the message in the queue is passed through to the VCP (Docklight). 
```c
void UART1_CheckForNewMessage(UART_DMA_Struct_t *msg)
{
	char *ptr;

	if(UART_DMA_RxMsgRdy(msg))
	{
		ptr = (char*)msg->rx.msgToParse->data;

		if(passthrough_flag)
		{
			UART_DMA_NotifyUser(&uart2_msg, ptr, strlen(ptr), false);
		}

		if(strncmp(ptr, "$GNRMC", strlen("$GNRMC")) == 0) // looking for $GNRMC message only
		{
			NMEA_GNRMC_Data(ptr); // parse message
		}
		else
		{
			// ignore rest of messages
		}
	}
}
```

### Parsing the NMEA messages
1. This is an example of parsing the `$GNRMC` message we received. 
2. Because there could be some parameters that don't have values, they are blank so there could be multiple sequential commas. Using `strtok` or `strtok_r` does not work correctly. 
3. For example, this message has several commas with no parameters in between. 
```
$GNRMC,000000.00,A,0000.00000,N,11740.42183,W,0.668,,300524,,,A*72
```

4. So instead we will use a custom function `strtok_f` which will correctly parse message with sequential commas.

```c
int NMEA_GNRMC_Data(char *msg)
{
	if(NMEA_CalculateChecksum(msg))
	{
		sprintf(NMEA_GNRMC_String, msg);

		sprintf(gnrmc_data.nmea, "%s", strtok_f(msg, ','));
		sprintf(gnrmc_data.time, "%s", strtok_f(NULL, ','));
		sprintf(gnrmc_data.status, "%s", strtok_f(NULL, ','));
		sprintf(gnrmc_data.lat, "%s", strtok_f(NULL, ','));
		sprintf(gnrmc_data.ns, "%s", strtok_f(NULL, ','));
		sprintf(gnrmc_data.lon, "%s", strtok_f(NULL, ','));
		sprintf(gnrmc_data.ew, "%s", strtok_f(NULL, ','));
		sprintf(gnrmc_data.spd, "%s", strtok_f(NULL, ','));
		sprintf(gnrmc_data.cog, "%s", strtok_f(NULL, ','));
		sprintf(gnrmc_data.date, "%s", strtok_f(NULL, ','));
#ifdef AD_4_10
		sprintf(gnrmc_data.mv, "%s", strtok_f(NULL, ','));
#endif
		sprintf(gnrmc_data.mvew, "%s", strtok_f(NULL, ','));
		sprintf(gnrmc_data.posMode, "%s", strtok_f(NULL, ','));
		sprintf(gnrmc_data.navStatus, "%s", strtok_f(NULL, ','));
	}

	return 0;
}
```

## Using the included Docklight file `STM32_GNSS_12_Click.ptp`
1. Start Docklight and open the `STM32_GNSS_12_Click.ptp` file.
2. Set Docklight UART parameters for `115200, None, 8, 1`
3. Sending the command `help` will show a list of commands available. 


