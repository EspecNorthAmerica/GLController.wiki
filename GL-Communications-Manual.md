[TOC]

# 1 OVERVIEW

## 1.1 Communication Protocol

The communication protocol of the GL Controller System allows communication between external equipment, such as a computer, and the GL Controller through a supported communication interface. Using commands sent from the computer, an operator can monitor chamber status, control chamber operation, and run programs. The GL Controller System supports several communication types, as described in the following sections.

### 1.1.1 TCP/IP Ethernet Interface 

TCP/IP (Transmission Control Protocol/Internet Protocol) is a suite of communication protocols used to exchange data between devices on a network. The GL Controller’s Ethernet communication uses TCP/IP and is provided by the ESPEC Web Controller, HMI Software Version 4.1 (EWC V4.1). TCP port 10001 or 57732 is used for socket communication with the GL Controller.

| Communication Protocol | Port Number |
|---------------|---------------|
| TCP/IP        | 10001    | 
| TCP/IP        | 57732   |

Ethernet communication for the GL Controller is provided by the EWC V4.1. The EWC V4.1 supports automatic network configuration through DHCP (Dynamic Host Configuration Protocol) or manual configuration using a static IP address. By default, it uses DHCP to obtain an IP address and other network settings from a DHCP server. If it cannot obtain an IP address through DHCP, it uses the following preconfigured fallback IP address and subnet mask:

| Network Setting | Fallback Value|
|---------------|---------------|
| IP Address    | 192.168.0.83  | 
| Subnet Mask   | 255.255.255.0 |
| Gateway       | 192.168.0.1   |


This protocol occurs when GL is connected directly to a computer or a network hub without the DHCP service.

A static IP address for the GL controller can also be configured and used on a DHCP network. Section 2.1.4 provides more details on IP address information on these types of network. 

### 1.1.2 RS-232C Interface

RS-232C (Recommended Standard-232) is a serial interface widely adopted for transmission between computers and peripheral devices based on a communication standard of the EIA (Electronic Industries Association). The interface connector will differ according to the connected computer. Check the specifications of your computer and prepare a cable that can make the signal connections via the RS-232C interface. 

The RS-232C was designed for slow, point-to-point, asynchronous communication. Its interface can be adapted using a USB converter for a computer that does not have an onboard serial port.   

### 1.1.3 RS-485 Interface

RS-485 is a serial interface standard for multipoint communication lines, adopted by the EIA (Electronic Industries Association). While RS-232C requires a one-to-one connection, RS-485 by contrast enables n-to-n connections. However, with the communication system used in this manual, the connection is one-to-n.

The RS-485 interface uses a DB-9 connector with RS-485 cable specified by ESPEC. A USB adapter is available for this type of interface. 

### 1.1.4 GP-BI (IEEE-488/HP-IB) Interface

GP-IB (General Purpose Interface Bus) is a standard parallel interface used for attaching sensors and programmable instruments to a computer. It is officially known as IEEE-488 (Standard No. 488 of the Institute of Electrical and Electronic Engineers [USA]) and was based on the HP-IB (Hewlett-Packard Interface Bus) standard protocol of Hewlett-Packard Company.

The GP-IB conforms to IEEE-488 which uses a communication cable compatible with IEEE-488 standard protocol. 

**_Note:_** GP-IB communication is currently not supported on the GL Controller System.  

## 1.2 Communication Process 

Data transmitted with the communication function consists of two types, called *Command Data* and *Response Data*. This data can be handled by all four communication interfaces (namely, Ethernet, GP-IB, RS232C and RS485).   

**_Note:_** The word **data** being used here refers to a "packet" of information represented by a stream of characters or binary digits (or bits). This single packet is what we called *data*. Data is not case sensitive; command data can be issued in lower case or upper case ASCII characters. 

### 1.2.1 Command Data 

Data sent from the computer to the GL chamber is treated as a command. Command data is further divided into two types: (1) Monitor Commands and (2) Setting Commands. 

| Type   | Description | 
|----------|------------------------------|
| Monitor Commands | These commands are used to monitor the chamber operating status or conditions inside the chamber.|
| Setting Commands | These commands are used to change the chamber operating mode or conditions inside the chamber, such as target temperature and humidity. |

### 1.2.2 Response Data 

Response data returned by the chamber in response to the command data is called a *response*. This response is divided into two types: (1) Reception status and (2) Monitor data. 

| Type   | Description | 
|----------|------------------------------|
| Reception Status | This response tells the computer whether the setting command sent was processed correctly or not. <ul><li> When the setting command is correctly processed, the response data (or message) appears as: “OK : setting command” </li><li> When the setting command is incorrectly processed, it appears as: “NA : error message” <br> For details on error messages, see Section 1.5. </li></ul> |
| Monitor Data  | This data is sent in response to monitor commands from the computer. <ul><li> When the monitor command is correctly processed, it appears as: “monitored data”. <br> See Section 3.2 for further details. </li><li>  When the monitor command is incorrectly processed, it appears as: “NA : error message” <br> See Section 1.5 for further details. </li></ul> |

## 1.3 Data Format 

Command data requires proper structure and syntax for the GL control system to understand and carry out the task. The following table outlines the command data and response data used by the four communication protocol covered in this manual. 

| Type | Command | Response |
|------|------------|----------|
| LAN  | [*Command Data*][delimiter] | [*Response Data*] [delimiter] |
| RS-485  | [*address*][*Command Data*][delimiter] | [*Response Data*] [delimiter] |
| RS-232C & GP-IB | [*Command Data*][delimiter] <br><br> **_Note:_** In consideration of compliance with the old transfer protocol, it is possible to recognize even if an address is added to the front of the above command. <br> [*address*][*Command Data*][delimiter] | [*Response Data*] [delimiter] |

**_Note:_** The delimiter is fixed with CRLF for all types of communication. 

Command data may consist of the main command(s) and optional parameter(s). They both are expressible in upper-case or lower-case ASCII text. Spaces between characters are automatically deleted or ignored; they are generally used for readability.  

## 1.4 Numerical Data Specifications 

The GL controller can handle three types of numeric data: *integer*, *real* and *integer/real* switchable data. 

| Data Type | Description |
|----------|------------------------------|
| Integer| Integer data include numbers of cycle, program number, time, etc. |
| Real | Real data involve heater output value, valid to the first decimal place (round off to the second decimal place and discard any decimals thereafter.) | 
| Integer/Real | Such data type apply to temperature settings and temperature measurements. The value is rounded off to the first decimal place; any digits after the first decimal place are discarded.   | 

For data that can be switched between integer and real numbers, switching is possible in manufacturer maintenance mode, as described in the following table. It depicts four switchable setting mode offered by manufacturer maintenance, processing for setting commands and monitor commands. 

| Mode | Setting Command | Monitor Command | 
|----|--------------------|--------------------|
| 0  | Treat as an integer   | Integer notation  |
| 1  | Treat as an integer   | Real number notation  |
| 2  | Treat as real number  | Integer notation  |
| 3  | Treat as real number  | Real number notation  |

**_Example:_** (Integer Notation) <br> The number is expressed by rounding off to the nearest whole number. Here is an example of integer notation used in a response to the monitor command: 

cmd> TEMP? <br>
rsp> 23,50,200,0 

**_Example:_** (Real Number Notation) <br> The number expressed by rounding off to the second decimal place. Here is an example of real notation used in a response to the monitor command: 

cmd> TEMP? <br>
rsp> 23.5,50.0,200.0,0.0 

**_Example:_** (Integer Notation) <br> The number expressed by rounding down to the one decimal place. Here is an example of integer notation used in a response to the setting command: 

cmd> TEMP,S23 <br>
rsp> OK. Setting  (set point is recognized as 23&deg;C)

cmd> TEMP,S23.6 <br>
rsp> OK. Setting  (set point is recognized as 23&deg;C)

**_Example:_** (Real Number Notation) <br> The number expressed by rounding down to the second decimal place. Here is an example of real number notation used in a response to the monitor command: 

cmd> TEMP,S23 <br>
rsp> OK. Setting  (set point is recognized as 23&deg;C)

cmd> TEMP,S23.6 <br>
rsp> OK. Setting  (set point is recognized as 23.6&deg;C)

cmd> TEMP,S23.69 <br>
rsp> OK. Setting  (set point is recognized as 23.6&deg;C)


## 1.5 Error Messages 

When command data sent from the computer has syntax errors (i.e., incorrect format or typo) and is not correctly processed by the GL controller, the chamber returns an “NA :” code attached with an error message as explained in the following table.

| Error Message	| Error Description | 	Example|
|-------------|----------------|--------------|
| CMD_ERR | Main command error | "ROM?" entered as "RUM?" |
| ADDR ERR | Incorrect address | Incorrect use of proper address | 
| PARA ERR	|Option parameter error	| Missing a required parameter or text entered for numerical-only parameter |
| DATA NOT READY | Specified data does not exist. | An unregistered program number was specified. |
| DATA OUT OF RANGE | Specified value outside the setting range| Specify "TEMP,S300" for the setting range of 0&deg;C to 200&deg;C. |
| PROTECT ON | Setting prohibited by network [Set Protection] - [Remote setting] is set to [ON] on the chamber.| Attempt to change the temperature set point while the remote setting is on |
| INVALID REQ | Unsupported function specified | A command related to the time signal was sent to a chamber not equipped with the time signal option. |
| CHB NOT READY | Command specified when the chamber is not ready to receive (see Table 3.11 for details) |	Attempt to change KEYPROTECT when the panel power is off "PRGM,PAUSE" (pause) was executed when the chamber was stopped. |

### 1.5 Program Operation vs Remote Operation 

Understanding the difference between "program operation" and "remote operation" is crucial. When changing the chamber from constant operation (the function for operating with the same settings) to an operation that changes automatically with the elapsed time, there exists two different methods referred to as *program operation* and *remote operation*. They are described in detail in the following sections. Familiarize yourself with the differences between the two and use them accordingly.

|        |                   |
|--------|-------------------|
| CAUTION| When working in or near the test area, do not use LAN or remote network operations. Sudden operation of the chamber can result in injury to those working in or near the area. If remote operation is possible, implement protective measures, such as enabling remote operation protection. For details about configuring the protection settings, refer to GL Controller Operation Manual, Section 6.5 for details. |

### 1.5.1 Program Operation

*Program operation* refers to an operation that uses program data that can be edited and executed on the instrumentation. The following table lists the advantages and disadvantages associated with this type. 

| Type     | Description |
|----------|------------------------------|
|Advantage | Operations are managed on the chamber until the program ends and are not affected by computer operations (including network connection issues and computer shutdown). |
|Disadvantage | No restrictions on the number of programs but storage space on the GL Controller System may affect how many programs can be stored. | 


### 1.5.2 Remote Operation

*Remote operation* refers to a single-step program operation that can be issued and executed from a computer remotely on the network. The following table lists the advantages and disadvantages associated with this type. 

| Type| Description |
|----------|------------------------------|
|Advantage | Operates on a remote computer; it does so without restrictions of the chamber (such as number of steps and programs); program instructions can be created. |
| Disadvantage | Affected by computer operations (including network connection issues and computer shutdown); careful consideration must therefore be given to the possibility of the program shutting down and no longer being executed. The computer that hosts the software must be connected at all time for the operation. Since program is not stored on the system, program step must be reissued for each operation. |

## 1.6 Data Transfer Specifications

The following procedure outlines the steps to send commands to and receive responses from the GL Controller System.

**_Procedure:_**

1. Send command to address 1.
2. Receive response from address 1.
3. Wait a fixed period of time depending on the type of command sent in step 1. See the following description regarding the delay time. 
4. Send command to address 1.

### 1.6.1 TCP/IP Communication 

The following diagram outlines the communication path taking place between the GL Controller System and the computer that hosts the communication protocol. 

The diagram depicts the two sets of arrowed paths (setting commands and monitor commands) taking place between the two devices. The first set occurs when a processable setting command is received and processed successfully. The second set occurs when a processable monitor command is received.

![LAN interface communication](https://espec.com/ewcimg/gl/figures/3413619986-cmd-LAN-processing-001.PNG)

### 1.6.2 GP-IB Communication 

When the protocol is set using the old mode, the echo back mode can be selected. When echo back is enabled, the chamber returns the response data in response to the command data from the host computer with the following format.

| Response Type    | Description                |
|----------|------------------------------|
| Setting Response | [reception-state-data] [delimiter ] |
| Monitor Response | [reception-state-data][delimiter][monitor-data][delimiter ]|


Therefore, when the response data to the delimiter is treated as a single data, the data transfer is as follows.


![GPIB interface communication; echo back enabled](https://espec.com/ewcimg/gl/figures/2527366109-gp-ib-001-enabled.PNG)


The following diagram depicts communication process when echo back is disabled. When echo back is disabled, the chamber does not return the response data in response to the command data from the host computer until the data transfer trigger is received.

On this network, "address,G" is sent to the chamber instead of the command data, and this is treated as the data transfer trigger.


![GPIB interface communication; echo back disabled](https://espec.com/ewcimg/gl/figures/2544509725-gp-ib-001-disabled.PNG)

### 1.6.3 Standard Communication with RS-232C/RS-483

Both RS-232C and RS-485 communication follow the standard protocol (similar to LAN Ethernet connection with the only difference between TCP/IP and serial). The following diagram depicts the communication process. 

![Interface communication via RS232 or RS485](https://espec.com/ewcimg/gl/figures/1589956747-cmd-RS232-485-processing-001.PNG)

### 1.6.4 Delay Time & Restrictions

The delay time for the monitor command is 0.2 seconds or longer. For a command with large processing load, a delay time can take up to 0.5 seconds. 

The delay time for the setting command is 0.5 seconds or longer. For a command with large processing load, a delay time of 1.0 second or more is required after the GL controller received the command.

**_Note:_** If there is response data, be sure to receive the response data before sending the next command. Otherwise, normal communication may not be possible. When sending commands to the same address, provide a delay time from the time reception is complete to the time the next command is sent. Otherwise, the network load may prevent normal control.

# 2 COMMUNICATION SETUP

## 2.1 GL Instrumentation 

The GL Controller System supports LAN, RS-485, RS-232, and GPIB communication. LAN communication is standard on all GL Controller Systems. The following figure shows the communication options on the Set Communication page.

![GL controller Set Communication Page](https://espec.com/ewcimg/gl/figures/S2_1-comm-page-002a.png)

| No. | Name | Description |
|--|--------|-------------------------|
| 1 | Path Indicator | Path to Set Communication; it indicates the path to the Set Communication via the Menu bar or the Hamburger menu |
| 2 | Communication Type | Lists of available communication protocols: RS-485, RS-232, GPIB, LAN. The LAN communication is standard, which is available on all GL controller systems. |
| 3 | Set LAN | Configuration page for LAN communication; it is the standard setting. |
| 4 | Network Status | Displays network status, interface and configuration protocol |
| 5 | Communication Test | Remote communication test via the GL native text commands. |

### 2.1.1 RS-485 Communication Setup 

RS-485 (Recommended Standard-485) is a serial interface for multi-point communication lines that was adopted by the Electronic Industries Association (EIA). Note: The RS-485 used here is the standard protocol. Echo back and protocol selection options are not available.  

The following figure depicts the RS-485 setup screen. If this communication type is available on your GL controller system, it is enabled via the Service menu (a menu only available to ESPEC service technician or engineer).  When attempting to communicate via the RS-485 protocol, make sure that the configuration on the client side has a matching set of parameters as illustrated in the figure (described in the accompanying table). This setting overrides any parameter on the client device.

![RS-485 Communication Setup Parameters](https://espec.com/ewcimg/gl/figures/S2_1_1-rs485-interface-001a.png)

| No.| Name | Description |
|--|--------|-------------------------|
|1	|COMM. Mode | Remote communication mode: Disabled, Monitor Only, Monitor and Control | 
|2  |Address|	Specify the address number from 1 to 16. The address number is assigned to identify the chamber. Make sure that it is not the same as the address of other chambers. |
|3  | Delimiter| End packet signal with delimiter with option CR, LF or CR + LF. Make sure to select CR + LF (default setting). |
|4  | Baud Rate| Select from 4800, 9600, and 19200. Default setting is 9600. |
|5  |	Parity| Select from None, Odd, and Even. Default setting is None.|
|6  |	Data Bits| Select from 8 and 7. Default setting is 8bits. |
|7  |	Stop Bits| Select from 1 and 2. Default setting is 1. |

**_Procedure:_** 

1. Select “Set RS-485 Interface” under the Set Communication page.

2. Set the address and transmission rate. After completing the settings, return to the Monitor Screen.

### 2.1.2 GPIB Communication Setup 

GPIB (General Purpose Interface Bus, aka IEEE-488) is a communication protocol that provides bidirectional communication and data transfer between multiple devices on the selected bus. If this communication type is available on your GL controller system, it is enabled via the Service menu (a menu only available to ESPEC service technician or engineer). The setting requires address and delimiter (CR, LF, EOI), as depicted in the following figure. 

The following figure depicts settings for address and delimiter for GPIB communication, displayed in the legacy setup screen, being used here for clarity purposes only. 

![GPIB Communication Setup](https://espec.com/ewcimg/gl/figures/2191654784-gpib-001a.PNG)

**_Procedure:_** 

1. Select “Set GPIB Interface” under the Set Communication page.

2. Set the address and delimiter (refer to example in the figure above). After completing the settings, return to the Monitor Screen.

**_Note:_** GPIB communication is currently unsupported on the GL Controller System. 

### 2.1.3 RS-232 Communication Setup

RS-232C is a serial communication interface commonly used to connect computers and peripheral devices. On a GL Controller System equipped with the RS-232C communication option, an ESPEC service technician or engineer enables the interface through the Service menu.

The following figure shows the address and delimiter fields on the legacy RS-232C setup screen for reference.

![RS-232C Communication Setup](https://espec.com/ewcimg/gl/figures/S2_1_3-rs232-interface-001.png)

Start from the Home page of the GL Controller System (EWC V4 UI).  

**_Procedure:_**

1. Select **Setup** in the Menu Bar.

2. Select **Configuration**, then **Set Communication**. 

    ![RS-232C Communication Setup](https://espec.com/ewcimg/gwc/figures/S2_1_3-step2-rs232-interface-001.png)

3. Select **Set RS-232C Interface** (see figure above). **_Note:_** If **Set RS-232C Interface** does not appear, the GL Chamber may lack the RS-232C option, or the installed option may need to be enabled. Contact ESPEC Service to verify the configuration.   

4. For Communication Mode, select Monitor Only to allow read commands only or Monitor and Control to allow both read and write commands. This example uses Monitor and Control.

    ![GL Communication Mode](https://espec.com/ewcimg/gwc/figures/S2_1_3-step4-rs232-interface-001.png)

5. Select Save, then select Yes to confirm. Return to the Monitor screen.


### 2.1.4 TCP/IP Network Interface Setup

The GL Controller System supports automatic network configuration through DHCP or manual configuration using a static IP address. By default, DHCP is enabled, allowing the system to obtain an IP address and other network settings from a DHCP server. The following figure shows an example of a DHCP-assigned IP address displayed on the Set Communication page.

![IP address used by GL provided by DHCP server](https://espec.com/ewcimg/gl/figures/S2_1_4-ip-dhcp-setting-001a.png)

**_Procedure:_** How to get to the network status in the above figure

1. Select **Setup** (or **Setup** button on the Home page)

2. Select **Configuration**

3. Select **Set Communication** and scroll down the page if necessary. 

The IP address in the red box (referenced by the arrow) is the one provided by the DHCP server and is being used by the GL controller in question. It is illustrated here as an example. If this box displays 192.168.0.83, then the GL controller is using its fallback IP address on a network without DHCP service. 

The network setting on the PC that communicates with the GL controller must be configured using the same Class C network protocol with the recommended IP address as follows: 

| Network Parameter | Recommended Value |
|-----------|------------|
| IP Address | 192.168.0.84 |
| Subnet Mask | 255.255.255.0 |
| Gateway | 192.168.0.1 |
| Preferred DNS Server | 8.8.8.8 |
| Alternate DNS Server | 8.8.4.4 |

As depicted in the following figure, the Set LAN screen displays the DHCP checkbox and the fallback network settings to be used by the GL controller in the absence of a DHCP service.

![DHCP protocol and Fallback IP address](https://espec.com/ewcimg/gl/figures/S2_1_4-network-parameters-001a.png)

The five fields below the DHCP box can be configured for the GL controller to completely use a static network protocol. The DHCP box must be unchecked in order to use the setting, as depicted in the following figure. 

![LAN network configuration and protocol](https://espec.com/ewcimg/gl/figures/S2_1_4-dhcp-setting-003a.png)

**_Note:_** If the DHCP box is unchecked but the fallback network paramters remain unchanged, the GL controller will use 192.168.0.83 as a static network IP address. 

The following table provides a breakdown of TCP/IP configuration. 

|No.| 	Name	|Description|
|--|--------|-------------------------|
|1 |Hostname | Displays the hostname of the GL Controller System; it can be used to access the GL controller UI via a Web browser. |
|2 |DHCP| Protocol option; when DHCP box is checked, IP address provided by DHCP server is used; when unchecked, the GL controller uses a static IP configuration, as shown. |
|3 | IP Address| Displays the current IP address of the GL Controller System |
|4 | Subnet Mask| Displays the network subnet mask of the system |
|5 | Gateway| Displays the gateway address for network connection points |
|6 | DNS1| Displays the primary Domain Name System, DNS1.  |
|7 | DNS2| Displays the secondary Domain Name System, DNS2. |


With LAN connection, direct communication with the GL controller via its native text commands can be accomplished remotely that can bypass control on the HMI or the Web browser interface. This type of communication uses this LAN Communication Test page locally on the HMI or remotely on the Web display. 

The following figure depicts this type of operation using the LAN Communication Test page (on the GL HMI), under the Set Communication page. 

![Command prompt and response buffer of LAN Communication Test page](https://espec.com/ewcimg/gl/figures/S2_1_4-command-rsp-control-buffers-001a.png)

|No.|	Name	|Description|
|--|--------|-------------------------|
|1 | Response Data | Displays responses returned by the GL controller; previously issued commands may be re-executed (re-invoked) by clicking on it. |
|2 | Command Prompt | Issue raw commands here; commands must contain command and delimiter, using the correct syntax of command structure. The prompt supports history; previous commands can be recalled with the up-arrow key for editing and re-invocation.|


**_Procedure:_**

1. Select **Setup**

2. Select **Configuration**

3. Select **Set Communication**   

4. Select **LAN Communication Test** (see arrow) 

    ![Command prompt and response buffer](https://espec.com/ewcimg/gl/figures/S2_1_4-step4-comm-test-001a.png)

2. In the command prompt (see arrow), enter: **date?** and press Enter; enter: **rom?** and press Enter; enter: **temp?** and press Enter. Results are shown as follows. 

    ![Command data and response data](https://espec.com/ewcimg/gl/figures/S2_1_4-step5-comm-test-001.png)

3. To exit the LAN Communication Test page, access any menu outside of this page. 

### 2.1.5 Command Operation vis SSH and Telnet Client 

Operation via the LAN Communication Test page (above) is still performed from within the GL controller on the HMI or the remote Web display. An alternative approach is via a terminal emulator such as Termite or PuTTY launched from a PC on the same network to communicate with the GL controller remotely.

**_Procedure:_**  Remote control via PuTTY 

1. Download the executable or installable package for the desired platform from the PuTTY official web site: https://www.putty.org. 

2. Look up the IP address of the GL controller on the Set Communication page, indicated by the IPv4 Address field, under the **eth0** column (see arrow).  

    ![How to locate IP address of GL Controller System](https://espec.com/ewcimg/gl/figures/S2_1_4-ip-dhcp-setting-001a.png)

3. Launch PuTTY on your PC and follow the procedure in the diagram to connect to the GL controller.
    - Enter IP address found in (2). Example: 10.30.200.247
    - Enter port number 10001 in the "Port" field (in place of default 22)
    - Select **Raw** for connection type
    - Click Open to start the communication session

    ![Network configuration on PuTTY](https://espec.com/ewcimg/gl/figures/2258019861-S6_1_5-putty-comm-001.PNG) 
 
4. Enter "date?" and press Enter; enter "rom?" and press Enter; enter "temp?" and press Enter. Results are shown below.

    ![PuTTY input commands and output responses](https://espec.com/ewcimg/gl/figures/1264660407-S6_1_5-putty-cmds-001.PNG) 
 
5. To end communication, click X and confirm the exit. 

## 2.2 How to Enable/Disable Remote Communication

Direct communication with the GL controller at the text-command level is achievable with the remote TCP or serial communication protocol. The following figure displays the **Set Protection** page under the **Setup** menu with two enable options: (i) Monitor Only and (ii) Monitor and Control. If the option is disabled (as depicted in the figure), remote command communication is not possible. Refer to the GL Controller Operation Manual (Section 2.10 and Section 6.5) for details. 

![Set Protection page with options to enable or disable remote access](https://espec.com/ewcimg/gl/figures/S2_2-set-protection-001a.png)

| No. | Description |
|---|----------------------------------------|
| 1 | HMI automatic login; when enabled users can log in using the localhost user. |
| 2 | Enable or disable changes on the UI.  | 
| 3 | Remote communication via TCP or serial interface can be controlled with Disabled, Monitor Only, and Monitor and Control options. When disabled, remote communication is blocked; when set to Monitor Only, monitor commands can be issued; when set to Monitor and Control, both monitor and set commands can be issued. | 
| 4 | Remote access to the GL Controller System with full control and operation via a Web-based device; e.g., access via a Web browser running on PC or handheld device on the local network.  |
| 5 | Configuration options for Multicast DNS (mDNS) name resolution on the local network. mDNS provides a quick way to resolution hostname on the local network; access to a device via its hostname need only include the dot local (.local) attached to the target hostname. This option is secondary to No. 3.| 

By default, the GL controller uses TCP for remote communication. If remote serial communication is desired and it is available as an optional feature on your GL Controller System, it can be set via the appropriate button.

**_Procedure:_** 

1. Log in as user with administrative privilege; the localhost user that the system uses is a viable option.
2. Access the Home page and press **Set Protection (User Settings)** (see arrow). 

    ![Accessing **Set Protection** settings option](https://espec.com/ewcimg/gl/figures/S2_2-set-protection-step2-001a.png)

    **_Note:_** If this button is not available, select **Setup** (in the menu bar), then press the **Set Protection (User Settings)** button (see arrow).

    ![Accessing **Set Protection** page from the Setup menu](https://espec.com/ewcimg/gl/figures/S2_2-set-protection-step2a-002a.png)

3. Press the **Monitor and Control** button in the Remote TCP Communication field (see arrow) 

    ![Enabling remote TCP communication](https://espec.com/ewcimg/gl/figures/S2_2-set-protection-step3-001a.png)

Section 2.1.5 of this manual provides details on how to use remote TCP communication via an SSH terminal emulator, called PuTTY. 

# 3 COMMANDS 

This chapter explains the application process and procedure of setting commands and monitor commands. Examples are included to demonstrate their application.

## 3.1 List of Commands 

The monitor and setting commands are shown in the following two tables, respectively. The following is a list of monitor commands for GL controller. 

Table 3.1: List of monitor commands.

| Monitor Command | Description           |
|----------|------------------------------|
| MODE?    | Monitors the operation mode |
| MON?     | Monitors the operation state |
| TEMP?    | Monitors information related to the temperature |
| HUMI?    | Monitors information related to the humidity |
| SET?     | Monitors information related to the refrigerator setting |
| REF?     | Monitors the output state of the refrigerator |
| RELAY?   | Monitors the time signal setting |
| %?       | Monitors the heater output control |
| EQUI MON? | Device (Equipment) setting monitor |
| CONSTANT SET? | Monitors the constant mode setting |
| RUN PRGM MON? | Monitors the operation state of the remote program that is operating | 
| RUN PRGM? | Monitors the settings of the remote program that is operating |
| PRGM MON? | Monitors the operation state of the program that is operating |
| PRGM SET? | Monitors the end setting, etc., of the program that is operating | 
| PRGM DATA? | Monitors the details of the program number |
| PRGM USE? | Monitors the number of set program numbers |
| ALARM? | Monitors information related to alarms | 
| KEYPROTECT? | Monitors the protection setting |
| TYPE? | Monitors the chamber information | 
| ROM? | Monitors the ROM version |
| MASK? | Monitors the interruption mask setting |
| SRQ? | Monitors the interruption status |
| DATE? | Monitors the date of the internal calendar |
| TIME? | Monitors the current time of the internal calendar |
| TIMER LIST? | Monitors the timer setting information |
| TIMER ON? | Monitors the number of the timer enabled for startup |
| TIMER USE? | Monitors the number of the set timer |
| SYSTEM SET? | Monitors the on-board specimen temperature information | 
| MON PTC? | Monitors the operation state (including specimen temperature information) | 
| SET PTC? | Monitors the specimen temperature control that is operating |
| PTC? | Monitors the specimen temperature control parameters | 
| PRGM DATA PTC? | Monitors the details of the program number (including specimen temperature information) |
|AIS? | Chamber information monitor for automatic inspection | 

**_Note:_** The question mark (?) attached to each command indicates a status request. It is part of the command; a syntax error message (CMD_ERR) will occur without it.  

The following table provides a list of the GL controller setting commands, listed in order based on *operating settings*, *program operation settings*, and *administrative settings*.   

Table 3.2: List of settings commands.

| Setting Command | Description | 
|----------|------------------------------|
| POWER | Turns the panel power ON/OFF. |
| TEMP  | Configures settings related to the temperature. | 
| HUMI  | Configures settings related to the humidity. | 
| SET   | Sets the refrigerator. | 
| RELAY | Sets the time signal. |
| MODE  | Sets the operation state. |
| CONSTANT SET | Constant value mode setting | 
| RUN PRGM | Sets and starts remote program operation. | 
| PRGM  | Controls the program that is operating. | 
| PRGM DATA WRITE | Edits the program data. |
| PRGM ERASE | Deletes the program data. | 
| KEYPROTECT | Sets protection. | 
| MASK  | Performs the mask setting of the SRQ status. |
| SRQ   | Clears the SRQ status. |
| DATE  | Changes the date of the internal calendar. |
| TIME | Changes the time of the internal calendar.|
| TIMER WRITE | Sets the timer. | 
| TIMER ERASE | Deletes the timer setting. | 
| TIMER | Starts the timer. | 
| TEMP PTC | Configures settings related to the specimen temperature in constant mode. |
| PTC | Sets the specimen temperature control parameters. | 

**_Note:_** The GL Controller System does not have a panel power supply key, and there is no "panel power supply OFF" operation. In general-purpose communication, "screen off and standby state" is treated as "panel power supply OFF." The "POWER" command in the table above is listed as a legacy command.  

## 3.2 Monitor Command Details 

Monitor commands follow the format as described in Section 1.3. In the following description, spaces and quotation marks ("") are used to highlight certain areas and specific commands, respectively.


**ROM version monitor**

| Main command | Option command |     Detailed Descriptions |
|------|------|-------------------------|
| ROM?  | -  | *Description:* Returns the version of the ROM for the temperature control unit of the chamber. <br> *Monitor command example:* "ROM?" <br> *Response data format:* "ROM type ROM version" <br> *Response example:* "GL-ENA 3.4.0"  |
|      | DISP  | *Description:* Returns the version of the ROM for the display unit of the chamber. <br> *Monitor command example: "ROM?, DISP" <br> *Response data format:* "ROM type ROM version" <br> *Response example:* "GL-ENA 4.0.0"  | 
|      | CONT  | *Description:* Returns the version of the ROM for the temperature control unit of the chamber. <br> *Monitor command example:* "ROM?, CONT" <br> *Response data format:* "ROM type ROM version" <br> *Response example:* "GL-ENA 3.4.0" | 


**Date monitor**

| Main command | Option command |     Detailed Descriptions |
|------|------|-------------------------|
| DATE? | -  | *Description:* Returns the date of the internal calendar. <br> *Monitor command example:* "DATE?" <br> *Response data format:* "Year.Month/Day" <br> *Response example:* "25.06/09" |


**Time monitor**

| Main command | Option command |     Detailed Descriptions |
|------|------|-------------------------|
| TIME? | - | *Description:* Returns the current time of the internal calendar. <br> *Monitor command example:* "TIME?" <br> *Response data format:* "Hour:Minute:Second" <br> *Response example:* "18:00:00" | 

**Interrupt information monitor**

| Main command | Option command |     Detailed Descriptions |
|------|------|-------------------------|
| SRQ? | - | *Description:* Returns the state of the SRQ status. <br> *Monitor command example:* "SRQ?" <br> *Response data format:* "SRQ1 SRQ2 SRQ3 SRQ4 SRQ5 SRQ6 SRQ7 SRQ8" <br> *Response example:*  "01000000" <br><br> SRQ1: Not used <br> SRQ2: When an alarm occurs on the chamber, 1 is set. <br>  SRQ3: When a single-step operation ends in remote program mode, 1 is set.<br> SRQ4: When the state transitions from power off to operation, or vice versa, 1 is set.<br> SRQ5: Not used <br> SRQ6: Not used <br> SRQ7: Reserved with the SRQ function for GPIB communication <br> SRQ8: Not used <br> <br> (Caution) <ul><li> If the MASK setting command is not used to set an interrupt mask, the appropriate SRQ will not become "1" even if an event allocated to SRQ occurs.(For details, see the MASK setting command.) </li><li> An SRQ status set to "1" will be retained even if the event is canceled. The SRQ status is reset in the following cases. <br> (1) When the "SRQ,RESET" setting command is sent <br> (2) When the chamber main power is turned off </li></ul> | 

**Interrupt mask monitor**

| Main command | Option command |     Detailed Descriptions |
|------|------|-------------------------|
| MASK? | - | *Description:* Returns the value of the mask interruption status setting bit (the value will be 0 or 1). <br> *Monitor command example:* "MASK?" <br> *Response data format:* "mask setting bit value" <br> *Response example:* "1" <br><br> For bit allocations, see the "SRQ?" monitor command.  | 

**Valid timer monitor**

| Main command | Option command |     Detailed Descriptions |
|------|------|-------------------------|
| TIMER ON? | - | *Description:* Returns the number of valid timers and the timer number. <br> *Monitor command example:* "TIMER ON?" <br> *Response data format:* "number-of-valid-timers [,timer-number] [,timer-number]" <br> *Response example:* "0" | 


**Timer usage monitor**

| Main command | Option command |     Detailed Descriptions |
|------|------|-------------------------|
| TIMER USE? | - | *Description:* Returns the number of set timers and the timer number. <br> *Monitor command example:* "TIMER USE?" <br> *Response data format:* "number-of-set-timers [,timer-number] [,timer-number]" <br> *Response example:* "2,0,1" | 


**Timer content monitor**

| Main command | Option command |     Detailed Descriptions |
|------|------|-------------------------|
| TIMER LIST? | 0 | *Description:* Returns the settings of the quick timer. <br> *Monitor command example:* "TIMER LIST?,0" <br> *Response data format:* "operation-mode ,set-time" or "stop-mode ,set-time" <br> *Response example:* For details about operation mode and stop mode, see Table 3.4 and Table 3.5. Returns "NA:DATA NOT READY" when timer data is not set. |
|  | 1 | *Description:* Returns the settings of timer 1 (start timer). <br> *Monitor command example:* "TIMER LIST?, 1" <br> *Response data format:* "timer-number ,start-mode ,operation-mode" <br> *Response example:* For details about start mode and operation mode, see Table 3.3 and Table 3.4. <br> Returns "NA:DATA NOT READY" when timer data is not set. | 
|  | 2  | *Description:* Returns the settings of timer 2 (start timer). <br> *Monitor command example:* "TIMER LIST?, 2" <br> *Response data format:* "timer-number ,start-mode ,operation-mode" <br> *Response example:* For details about start mode and operation mode, see Table 3.3 and Table 3.4. <br> Returns "NA:DATA NOT READY" when timer data is not set. | 

Table 3.3 Start mode details 

| Setting | Response data display | Response example |
|-------------------------|-------------------------|-------------------------|
| First execution mode | "MODE 1, start-date,start-time" | "MODE 1,25.03/04,10:00" |
| Weekly execution mode | "MODE 2,start-day,start-time" | "MODE 2,SAT,23:00" |
| Daily execution mode | "MODE 3,start-time" | "MODE 3,0:00" | 

  

The start days are expressed as follows. Monday: "MON"; Tuesday: "TUE" ; Wednesday: "WED"; Thursday: "THU"; Friday: "FRI"; Saturday: "SAT"; Sunday: "SUN".


Table 3.4 Operation mode details 

| Setting | Response data display | Response example | 
|---------------|----------------------------|------------------|
| Program operation | "RUN, program-number,step-number" | "RUN,RAM:1,STEP1" |
| Constant operation | "CONSTANT" | "CONSTANT"  |

**_Note:_** The program numbers are expressed as follows: "RAM:1" to "RAM:xx", where x is the slot number of the program stored on the GL Controller System. 

Table 3.5 Stop mode details 

| Setting | Response data display | Response example | 
|---------------|----------------------------|------------------|
| All operation stopped | "STANDBY" | "STANDBY" |
| Panel power off | "OFF" | "OFF" | 

**Alarm status monitor**

| Main command | Option command |     Detailed Descriptions |
|------|------|-------------------------|
| ALARM? | - | *Description:* Returns the number of occurring alarms and the alarm number. <br> *Monitor command example* "ALARM?" <br> *Response data format* "number-of-alarms [,alarm-number] [,alarm-number]..." <br> *Response example* "2,1,7" <ul><li> For details about the alarm numbers, see "Operation manual: Basic guide". </li><li> The same alarm numbers are not counted in the number of alarms. </li><li> The maximum number of occurring alarms is 16. </li></ul>  | 


**Key protection monitor**

| Main command | Option command |     Detailed Descriptions |
|------|------|-------------------------|
| KEY PROTECT? | - | *Description:* Returns the key protection state. <br> *Monitor command example:* "KEY PROTECT?" <br> *Response data format:* "key-protection-state" <br> *Response example:* "ON" <ul><li> "Key-protection-state" of the response is as follows, according to the key protection state. Key protection on "ON". Key protection off "OFF". </li><li> "Key protection on" refers to the fact that either setting change protection or operation protection is on. (The remote setting protection state cannot be recognized.) </li></ul> | 

**_Note:_** This command is recognized and accepted by the GL controller as a single- or double-word command; i.e., "KEYPROTECT?" or "KEY PROTECT?". 

**Chamber type monitor**

| Main command | Option command |  Detailed Descriptions   |
|------|------|-------------------------|
| TYPE? | - | *Description:* Returns the type of sensor connected to the temperature controller, the type of temperature controller, and the set temperature upper limit.  <br> *Monitor command example:* "TYPE?" <br> *Response data format:* "dry-bulb-sensor-type[, wet-bulb-sensor-type], temperature-controller-type, set-temperature-upper-limit" <br> *Response example:* "T, T, GL, 185.0" <ul><li> The sensor type is as follows: T thermocouple sensor "T"  </li><li> "Wet-bulb-sensor-type" is omitted for temperature-only chambers. </li><li> "Set-temperature-upper-limit" is a valid real number expression to the first decimal place. </li></ul> | 


**Operation mode monitor**

| Main command | Option command |  Detailed Descriptions     |
|------|------|-------------------------|
| MODE? | -     | *Description:* Returns the chamber operation state. <br> *Monitor command example:* "MODE?" <br> *Response data format:* "operation-state" <br> *Response example:* "CONSTANT" <ul><li> "Operation-state" is as follows, according to the chamber operation state. <br> Panel power off "OFF" <br> All operation stopped "STANDBY" <br> Constant operation state "CONSTANT" <br> Program/remote operation "RUN" </li><li> "Program/remote operation state" refers to the following states. </li><li> Program operating, program operation paused, program operation end (hold state), remote program operation, remote program paused, remote program end (hold state) </li></ul> | 
|      | DETAIL | *Description:* Returns the (detailed) chamber operation state. <br> *Monitor command example:* "MODE?, DETAIL" <br> *Response data format:* "operation-state" <br> *Response example:*  "CONSTANT" <ul><li>  "Operation-state" is as follows, according to the chamber operation state. <br> Panel power off: "OFF" <br> All operation stopped: "STANDBY" <br> Constant operation state: "CONSTANT" <br> Program operation state: "RUN" <br> Program paused: "RUN PAUSE" <br> Program operation end (hold) state: "RUN END HOLD" <br> Remote program operation state:  "RMT RUN" <br> Remote program paused: "RMT RUN PAUSE" <br> Program operation end (hold) state: "RMT RUN END HOLD" </li></ul> | 
**Test area state monitor**

| Main command | Option command |  Detailed Descriptions     |
|------|------|-------------------------|
| MON? | - | *Description:* Returns the chamber test area state. <br> *Monitor command example:* "MON?" <br> *Response data format:* "measured-temperature, [measured-humidity] ,operation-mode, number-of-alarms-occurring" <br> *Response example:* "21.9, 0, STANDBY, 0" <ul><li> "Operation-mode" has the same response as "MODE?". </li><li> "Measured-humidity" is omitted for temperature-only chambers. </li><li> "Measured-temperature" is a valid real number expression to the first decimal place. </li><li> "Measured-humidity" is an integer expression. </li></ul> |
|      | DETAIL |*Description:* Returns the (detailed) chamber operation state. <br> *Monitor command example:* "MON?, DETAIL" <br> *Response data format:*"measured-temperature, [measured-humidity] ,operation-mode, number-of-alarms-occurring" <br> *Response example:* "21.9, 0, STANDBY, 0" <ul><li> "Operation-mode" has the same response as "MODE?, DETAIL". </li><li> "Measured-humidity" is omitted for temperature-only chambers. </li><li> "Measured- temperature" is a valid real number expression to the first decimal place. </li><li> "Measured-humidity" is an integer expression. </li></ul> | 


**Temperature setting monitor**

| Main command | Option command |  Detailed Descriptions     |
|------|------|-------------------------|
| TEMP? | - | *Description:* Returns the temperature parameter. <br> *Monitor command example:* "TEMP?" <br> *Response data format:* "measured-temperature ,temperature-set-point ,temperature-upper-limit-alarm-value ,temperature-lower-limit-alarm-value" <br> *Response example:* "23.0, 85.0, 105.0, -75.0" <ul><li> All values are valid real number expressions to the first decimal place.  </li><li> The current controllable set point is set to the temperature set point. </li><li> The current valid alarm values are set as the upper and lower limit alarm values. </li><li> When the panel power is off or in standby, the set points for constant setup No. 1 and alarm values are set. </li></ul> |

**Humidity setting monitor**

| Main command | Option command |  Detailed Descriptions    |
|------|------|-------------------------|
| HUMI? | - | *Description:* Returns the humidity parameter. <br> *Monitor command example:* "HUMI?" <br> *Response data format:* "measured-humidity,humidity-set-point,humidity-upper-limit-alarm-value,humidity-lower-limit-alarm-value" <br> *Response example:* "10.3, 10.0, 100.0, 0.0" **_Note:_** If humidity feature is not available or turned OFF, the response is: 0.0, OFF, 100.0, 0.0" <ul><li> All values are integer expressions. </li><li> Returns "NA:INVALID REQ" for temperature-only chambers. </li><li> The current controllable set point is set to the humidity set point. </li><li> When humidity control is disabled, the humidity set point is set to "OFF". </li><li> The current valid alarm values are set as the upper and lower limit alarm values. </li><li> When the panel power is off or in standby, the set points for constant setup No. 1 and alarm values are set. </li></ul> |


**Refrigeration capacity setting monitor**

| Main command | Option command |  Detailed Descriptions     |
|------|------|-------------------------|
| SET? | - | *Description:* Returns the refrigeration capacity set point of the chamber. <br> *Monitor command example:* "SET?" <br> *Response data format:* "refrigeration-capacity-set-point" <br> *Response example:* "REF9" <br><br> "Refrigeration-capacity-set-point" has the following response, according to the refrigeration capacity set point. <ul><li> Manual REF0 to REF8. Manual setting has a range of set point: <br>  REF0:0, REF1-REF2:25%, REF3-REF4:50%, REF5-REF6:75%, REF7-REF8:100%. For example, REF3 and REF4 both refer to the capacity setting of 50%, with REF3 used for the setting and referencing. <br> REF0 = 0, REF1 = 25%, REF3 = 50%, REF5 = 75%, REF7 = 100% </li><li>  Auto REF9 </li></ul> |

**Refrigeration output monitor**

| Main command | Option command |  Detailed Descriptions      |
|------|------|-------------------------|
| REF? | - | *Description:* Returns the number of equipped refrigerators and their operation state. <br> *Monitor command example:* "REF?" <br> *Response data format:* "number-of-equipped-refrigerators, operation-state-of-refrigerator-1[, operation-state-of-refrigerator-2]" <br> *Response example:* "2, OFF1, OFF2" or "1, ON1" <br> The refrigerator "operation-state" has the following response. <ul><li> Refrigerator operating ONxx </li><li> Refrigerator stopped OFFxx </li></ul> |

**Relay or Time Signal monitor**

| Main command | Option command |  Detailed Descriptions      |
|------|------|-------------------------|
| RELAY? | - | *Description:* Returns the number of enabled relay contact outputs and their numbers. <br> *Monitor command example:* "RELAY?" <br> *Response data format:* "number-of-enabled-relays, [relay-number, relay-number,relay-number]..." <br> *Response example:* "2,1,2"  |

**Heater output monitor**

| Main command | Option command |  Detailed Descriptions      |
|------|------|-------------------------|
| %? | - | *Description:* Returns the number of controllable heaters and their heater output values. <br> *Monitor command example:* "%?" <br> *Response data format:* "number-of-heaters, heater-output-value[,humidifying-heater-output-value]" <br> *Response example:* "2, 73.1, 0.0" <ul><li> "Humidifying-heater-output-value" is omitted for temperature-only chambers. </li><li> "Heater-output-value" is a valid real number expression to the first decimal place. </li></ul> |

**Constant monitor**

With the GL controller, the monitor command "CONSTANT SET?" has extensive optional parameters to probe and list the setting parameters (or values) in all three Constant setups (namely, Constant 1, 2 and 3). If the command is issued without the Constant number, Constant 1 will be used. Descriptions and examples of the use of this command and its parameters are listed as follows. 

| Main command | Option | Parameter  |  Detailed Descriptions     |
|--------|-----|---------|--------------------------------|
| CONSTANT SET? | 1 | TEMP | *Description:* Returns the temperature setting in constant mode (No. 1). <br> *Monitor command example:* "CONSTANT SET?, 1, TEMP" <br> *Response data format:* "temperature setting value of Constant 1, control permission" <br> *Response example:* "85.0, ON" <ul><li> Temperature setting value is expressed as a real number valid up to the first decimal place (which can be specified in manufacturer maintenance mode). For Constant mode number 2, replace "1" with "2" in the above command. To read temperature setting for Constant 3, use "3" in place of "1" in the above command; i.e., "CONSTANT SET?, 3, TEMP" </li><li> Control permission is always "ON". </li></ul> |
|    | 1 | HUMI | *Description:* Returns the humidity set point in constant mode (No. 1).  <br> *Monitor command example:* "CONSTANT SET?, 1, HUMI" <br> *Response data format:* "humidity-setpoint of Constant No. 1, control-permission" <br> *Response example:* "80, ON" <ul><li> "Humidity-setpoint" is an integer expression. </li><li> "Control-permission" has the following response. <br> Humidity control on: "ON"  <br>  Humidity control off: "OFF" <br> To read setting values for Constant No. 2, replace "1" with "2" in the above command; the same applies for reading Constant No. 3 Setup. </li></ul> |
|    | 1 | REF | *Description:* Returns the refrigerator setting in constant mode (No. 1).  <br> *Monitor command example:* "CONSTANT SET?, 1, REF" <br> *Response data format:* "Refrigerator setting" <br> *Response example:* "AUTO" <br> The refrigerator setting varies depending on the number of equipped refrigerators and the auto/manual settings.  <ul><li> Auto setting: "AUTO" </li><li> Manual setting: "OFF", "25", "50", “75”, "100". They have the following meaning: <br> Stop: "OFF" <br> Output (Small): "25" <br> Output (Medium): "50" <br> Output (Moderate): “75” <br> Max. Output: "100" </li></ul> |
|    | 1 | RELAY | *Description:* Returns the relay set point in constant mode (No. 1). <br> *Monitor command example:* "CONSTANT SET?, 1, RELAY" <br> *Response data format:* "number-of-enabled-relays [,relay-number] [,relay-number]..." <br> *Response example:* "2, 1, 2" or "0" <br> The target is the relay output selected as the time signal option. |


**Program execution monitor**

| Main command | Option command |  Detailed Descriptions    |
|------|------|-------------------------|
| PRGM MON? | - | *Description:* Returns the operation state parameter when a program is operating. <br> *Monitor command example:* "PRGM MON?" <br> *Response data format:* "step-number-being-executed, temperature-set-point[, humidity-set-point], remaining-time, remaining-counter-A, remaining-counter-B" <br> *Response example:* "1, 23.0, 50.0, 01:59, 0, 0" <ul><li> When a program is not operating, "NA:CHB NOT READY" is returned. *Note:* Remote program operation is an exception to this monitor command. </li><li> The control set points at this time are set to the temperature and humidity set points. When humidity control is disabled, "OFF" is set. </li><li> "Humidity-set-point" is omitted for temperature-only chambers. </li></ul> | 
|   | EXT1 | *Description:* Returns the operation state parameter when a program is operating. <br> *Monitor command example:* "PRGM MON?, EXT1" <br> *Response data format:* "step-number-being-executed, temperature-set-point[, humidity-set-point], remaining-time, remaining-counter-A, remaining-counter-B" <br> *Response example:* "1, 80.0, OFF, 00:30:00, 9, 0" *Note:* The "EXT1" option in the command returns hours:minutes:seconds formats. <ul><li> When a program is not operating, "NA:CHB NOT READY" is returned. *Note:* Remote program operation is an exception to this monitor command. </li><li> The control set points at this time are set to the temperature and humidity set points. When humidity control is disabled, "OFF" is set. </li><li> "Humidity-set-point" is omitted for temperature-only chambers. </li></ul> | 


**Program assignment monitor**

| Main command | Option command |  Detailed Descriptions   |
|------|------|-------------------------|
| PRGM SET? | - | *Description:* Returns information with program location, program name and end setting, etc., of the program operation being executed. <br> *Monitor command example:* "PRGM SET?" <br> *Response data format:* "program-location, program-name, end-condition" <br> *Response example:* "RAM:6, Humidity Fluctuation, END(STANDBY)" <ul><li> When a program is not operating, "NA:CHB NOT READY" is returned.(Remote program operation is an exception to this monitor command.) </li><li> "Program-location" is the slot number program was stored in which has the following response, according to the program number being executed: RAM:1 to RAM:xx, where x is the number of the program which is limited by the storage space of the GL Controller System. </li><li> "End-condition" has the following description, according to the end condition of the program data. (1) When panel power is off after the program ends: END(OFF)" (2)  When operation stops after the program ends: "END(STANDBY)" (3) When constant operation starts after the program ends: "END(CONSTANT)" (4) When the final settings are retained after the program ends: "END(HOLD)" (5) When a separate program number starts after the program ends: "END(RUN)"  </li></ul> | 


**Report locations of programs on the system**

| Main command | Option command | Detailed Descriptions    |
|------|------|-------------------------|
| PRGM USE? | - | *Description:* Returns the location (slot numbers) of program currently stored on the system. <br> *Monitor command example:* "PRGM USE?" <br> *Response data format:* "program-location-slot-number" <br> *Response example:* "46, 3, 1, 2, 4, 5, 8, 9, 10, 12, 14, 20, 41, 44, 45, 46" <ul><li> When no program is stored on the system, "0" is returned. </li></ul>  | 
|  | RAM: <br> slot number | *Description:* Returns the program name of the specified program number and the edit or creation date. <br> *Monitor command example:* "PRGM USE?, RAM:46" <br> *Response data format:* "program-name,creation-date" <br> *Response example:* "PAUL3LOOPS, 25.08/08" <ul><li> Specify the program number (slot number) as RAM:xx, where x is the slot number of the program in question. </li><li> Returns "NA:DATA NOT READY" when program data is not set. </li></ul>   | 

**Program data monitor**

Program data command "PRGM DATA?" offers several separate parameters to specify the details of the listed program. These are: "PRGM DATA?, RAM:#"; "PRGM DATA?, RAM:#, STEP#"; "PRGM DATA?, RAM:#, DETAIL"; "PRGM DATA?, RAM:#, EXT1"; "PRGM DATA?, RAM:#, CONSTANT". **_Note:_** Both "PRGM DATA?, RAM:#, EXT1" and "PRGM DATA?, RAM:#, CONSTANT" are equivalent. These commands are outlined as follows. 

| Main command | Option command |  Detailed Descriptions    |
|------|------|-------------------------|
| PRGM DATA? | RAM: program number | *Description:* Returns the details of the specified program number (slot number). <br> *Monitor command example:* "PRGM DATA?, RAM:23" <br> *Response data format:* "number-of-steps, program-name, counter-A-setting,counter-B-setting, end-condition" <br> *Response example:* "10, < PAUL CNTR3 >, COUNT, A(1.3.1), B(3.6.1), END(STANDBY)" <ul><li> Remote program operation is an exception to this monitor command. </li><li> Returns "NA:DATA NOT READY" when data is not set, or when program consists of two or more loops, e.g., three counters. </li><li> Specify the program number. </li><li> "Program-name" is expressed in between angle brackets (<>). </li><li> "Counter-A" and "counter-B" are expressed as follows. <br> COUNT, A(1. 3. 10)= COUNT, A(repeating start step number, repeating end step number, number of repeat cycles) </li><li> "End-condition" has the following description, according to the end condition of the program data. <br> When panel power is off after the program ends: "END(OFF)" <br> When operation stops after the program ends: "END(STANDBY)" <br> When constant operation starts after the program ends: "END(CONSTANT)" <br> When the final settings are retained after the program ends: "END(HOLD)" <br> When the next program operation starts after the program ends: "END(RUN:program-number)" </li></ul>  | 
|  | RAM: program number, STEPxx | *Description:* Returns the information of the specified step data. <br> *Monitor command example:* "PRGM DATA?, RAM:23, STEP1" <br> *Response data format:* "step-number, temperature-set-point, temperature-gradient [, humidity-set-point, humidity-gradient], time-setting, exposure-setting, refrigerator-setting[, time-signal-setting], paused-setting " <br> *Response example:* "1, TEMP30.0, TEMP RAMP OFF, HUMIOFF, HUMI RAMP OFF, TIME00:02, GRANTY OFF, REF9, RELAY ON, PAUSE OFF" <ul><li> Remote program operation is an exception to this monitor command. </li><li> Returns "NA:DATA NOT READY" when data is not set. </li><li> Specify the program number as a value between 1 and x, where x is the maximum number (i.e., slot number) specified by the stored program. </li><li> "Humidity-set-point" and "humidity-gradient" are omitted for temperature-only chambers. </li></ul> | 
|  | RAM: program number, DETAIL | *Description:* Returns the step information of the specified program pattern. <br> *Monitor command example:* "PRGM DATA?, RAM:23, DETAIL" <br> *Response data format:* "temperature-warning-upper-limit-absolute-value, temperature-warning-lower-limit-absolute-value [, humidity -warning-upper-limit-absolute-value] [,humidity -warning-lower-limit-absolute-value] temperature-start-setting [, start-temperature-setting] [, humidity-start-setting] [, start-humidity-setting]" <br> *Response example:* "185.0, -75.0, 100, 0, TEMPOFF, HUMIOFF" <ul><li> Remote program operation is an exception to this monitor command. </li><li> Returns an error message when no PGM data is set: "NA:DATA NOT READY" </li><li> Specify the program number as a value between 1 and x, where x is the maximum number (i.e., slot number) specified by the stored program. </li><li> "Temperature-start-setting" is set as follows. <br> When the temperature start setting is disabled: "TEMPOFF" <br>  When the temperature start setting is a measured value: "TEMPPV" <br>  When the temperature start setting is a set value: "TEMPSV" </li><li> "Humidity-start-setting" is set as follows. <br> When the humidity start setting is disabled: "HUMIOFF" <br> When the humidity start setting is a measured value: "HUMIPV" <br> When the humidity start setting is a set value: "HUMISV" </li><li> "Temperature-warning-upper-limit-absolute-value" and "temperature-warning-lower-limit-absolute-value" are real number expressions. </li><li> "Humidity-warning-upper-limit-absolute-value" and "humidity-warning-lower-limit-absolute-value" are integer expressions. (These are omitted for temperature-only chambers.) </li><li> The temperature set point of the temperature start setting is set with the same format as the temperature set point. (This is omitted when the temperature start setting is "TEMPOFF" or "TEMPPV".) </li><li> The humidity set point of the humidity start setting is set with the same format as the humidity set point. (This is omitted when the humidity start setting is "HUMIOFF" or "HUMIPV".) </li></ul> | 

**Specimen temperature information monitor**

| Main command | Option command |  Detailed Descriptions    |
|------|------|-------------------------|
| SYSTEM SET? | PTS | *Description:* Returns the on-board information of the specimen temperature monitor function. <br> *Monitor command example:* "SYSTEM SET?, PTS" <br> *Response data format:* "On-board-information" <br> *Response example:* "MON" <ul><li> "On-board-information" has the following response. <br> When equipped with a specimen temperature monitor function: "MON" <br> When not equipped with a specimen temperature monitor function: "OFF" </li></ul>  |
|  | PTC | *Description:* Returns the on-board specimen temperature information. <br> *Monitor command example:* "SYSTEM SET?, PTC" <br> *Response data format:* "On-board-information" <br> *Response example:* "ON" <ul><li> "On-board-information" has the following response. <br> When equipped with a specimen temperature monitor function: "ON" <br> When not equipped with a specimen temperature monitor function: "OFF" </li></ul>  |
|  | PTCOPT | *Description:* Returns the on-board specimen temperature information. <br> *Monitor command example:* "SYSTEM SET?, PTCOPT" <br> *Response data format:* "On-board-information" <br> *Response example:* "MC" <ul><li> "On-board-information" has the following response. <br> When not equipped with a specimen temperature: "OFF"  <br> When equipped with a specimen temperature (monitor only): "M"  <br> When equipped with a specimen temperature (specimen temperature control only): "C" <br> When equipped with a specimen temperature (monitor and specimen temperature control): "MC" </li></ul>  |

**Test area state monitor with detail of specimen information**

| Main command | Option command |  Detailed Descriptions    |
|------|------|-------------------------|
| MON PTC? | - | *Description:* Returns the chamber test area state (including specimen temperature control). <br> *Monitor command example:* "MON PTC?" <br> *Response data format:* "specimen-temperature, measured-temperature, [measured-humidity] ,operation-mode, alarm-number" <br> *Response example:* "100.3, 102.2, 50, CONSTANT, 0" <ul><li> "Operation-mode" has the same response as "MODE?". </li><li> "Measured-humidity" is omitted for temperature-only chambers. </li><li> "Specimen-temperature" and "measured-temperature" are valid real number expressions to the first decimal place. </li><li> "Measured-humidity" is an integer expression. </li><li> When specimen temperature control is disabled, an error message is returned. Error message: "NA:INVLID REQ" </li></ul> |

**Monitor specimen control temperature settings**

| Main command | Option command |  Detailed Descriptions    |
|------|------|-------------------------|
| TEMP PTC? | - | *Description:* Returns the chamber test area state (including specimen temperature control). <br> *Monitor command example:* "TEMP PTC?" <br> *Response data format:* "specimen-temperature, measured-temperature, [measured-humidity] ,operation-mode, alarm-number" <br> *Response example:* "OFF, 999.9, 999.9, OFF, OFF, OFF, OFF" <ul><li> "Operation-mode" has the same response as "MODE?". </li><li> "Measured-humidity" is omitted for temperature-only chambers. </li><li> "Specimen-temperature" and "measured-temperature" are valid real number expressions to the first decimal place. </li><li> "Measured-humidity" is an integer expression. </li><li> When specimen temperature control is disabled, an error message is returned. Error message: "NA:INVLID REQ" </li></ul> |

**Operating specimen temperature control monitor**

| Main command | Option command | Detailed Descriptions    |
|------|------|-------------------------|
| SET PTC? | - | *Description:* Returns the specimen temperature control state. <br> *Monitor command example:* "SET PTC?" <br> *Response data format:* "specimen-temperature-control-status,maximum-deviation-for-specimen-temperature-control,minimum-deviation-for-specimen-temperature-control" <br> *Response example:* "ON, 20.0, -20.0" <ul><li> "Specimen-temperature-control-status" has the following response. <br> Specimen temperature control enabled: "ON" <br> Specimen temperature control disabled: "OFF" </li><li> "Maximum-deviation-for-specimen-temperature-control" and "minimum-deviation-for-specimen-temperature-control" are valid real number expressions to the first decimal place. </li><li> If the chamber is not in operating status, the response is as follows: "OFF, OFF, OFF" </li><li> When the chamber is operating but specimen temperature control is disabled, the response is as follows: "OFF, maximum-deviation-for-specimen-temperature-control, minimum-deviation-for-specimen-temperature-control" </li><li>  When the chamber is operating and specimen temperature control is enabled but the setting is disabled, the response is as follows: "ON, maximum-deviation-for-specimen-temperature-control, minimum-deviation-for-specimen-temperature-control" </li><li>  When specimen temperature control is disabled, an error message is returned. Error message: "NA:INVLID REQ" </li></ul> |

**Specimen temperature control parameter monitor**

| Main command | Option command |  Detailed Descriptions    |
|------|------|-------------------------|
| PTC? | - | *Description:* Returns the setting parameter related to specimen temperature control. <br> *Monitor command example:* "PTC?" <br> *Response data format:* "upper-limit, lower-limit, P-parameter, filter-value, I-parameter, option-setting-1, option-setting-2" <br> *Response example:* "150.0, -40.0, 1.0, 36.0, 2.0, 0.0, 0.0" <ul><li> Each parameter is a valid real number expression to the first decimal place. </li><li> "Option-setting-1" and "option-setting-2" are unused. </li><li> When specimen temperature control is disabled, an error message is returned. Error message: "NA:INVLID REQ" </li></ul> |

**Program data monitor with temperature detail**

| Main command | Option command | Detailed Descriptions    |
|------|------|-------------------------|
| PRGM DATA PTC? | RAM: Program number | *Description:* Returns the details of the specified program slot number, including specimen temperature control information. <br> *Monitor command example:* "PRGM DATA PTC?, RAM:23" <br> *Response data format:* "number-of-steps, program-name, counter-A-setting, counter-B-setting, end-condition" <br> *Response example:* "10, <PAUL CNTR3>, COUNT, A(1.3.1), B(3.6.1), END(STANDBY)" <ul><li> Remote program operation is an exception to this monitor command. </li><li> Returns "NA:DATA NOT READY" when data is not set. </li><li> Specify the program number as a value between 1 and x, where x is the maximum number (i.e., slot number) specified by the stored program. </li><li> "Pattern-name" is expressed with angle brackets (<>) added. </li><li> "Counter-A" and "counter-B" are expressed as follows: COUNT, A(x. x. x) = (repeating start step number, repeating end step number, number of repeat cycles) </li><li> "End-condition" has the following description. <br> When panel power is off after the program ends: "END(OFF)" <br> When constant operation starts after the program ends: "END(CONSTANT)" <br> When the next program operation starts after the program ends: "END(RUN:slot-number)" <br> When the final settings are retained after the program ends: "END(HOLD)" </li></ul> |
|  | RAM: Program number, STEPxx| *Description:* Returns the step information of the specified program pattern. <br> *Monitor command example:* "PRGM DATA PTC?, RAM:23, STEP1" <br> *Response data format:* "step-number, temperature-set-point, temperature-gradient, specimen-temperature-status[,humidity-set-point, humidity-gradient], time-setting, soak-time-control-setting [, refrigerator-setting] [, enabled-external-output-setting], paused-setting, maximum deviation, minimum deviation" <br> *Response example:* "1, TEMP30.0, TEMP RAMP OFF, PTC OFF, HUMIOFF, HUMI RAMP OFF, TIME00:02, GRANTY OFF, REF9, RELAY ON, PAUSE OFF, DEVP10.0, DEVN-10.0" <ul><li> Remote program operation is an exception to this monitor command. </li><li> Returns "NA:DATA NOT READY" when data is not set. </li><li> Specify the program number as a value between 1 and x, where x is the maximum number (i.e., slot number) specified by the stored program. </li><li> The specimen temperature status response is as shown below.  <br> Specimen temperature control enabled: "ON" <br> Specimen temperature control disabled: "OFF" </li><li> "Humidity-set-point" and "humidity-gradient" are omitted for temperature-only chambers. </li><li> When humidity control is disabled, "humidity-set-point" is set to "OFF". </li><li> "Enabled-external-output-setting" is omitted when there is no enabled external output setting. </li><li> When paused, "PAUSE ON" is displayed, and when disabled, "PAUSE OFF" is displayed. </li></ul> |
|  | RAM: Program number, DETAIL | *Description:* Returns the step information of the specified program number.  <br> *Monitor command example:* "PRGM DATA PTC?, RAM:23, DETAIL" <br> *Response data format:* "temperature-warning-upper-limit-absolute-value, temperature-warning-lower-limit-absolute-value [, temperature-warning-upper-limit-absolute-value] [, temperature-warning-lower-limit-absolute-value] temperature-start-setting [, start-temperature-setting] [, humidity-start-setting] [, start-humidity-setting]" <br> *Response example:*"185.0, -75.0, 100, 0, TEMPOFF, HUMIOFF" <ul><li>  Remote program operation is an exception to this monitor command. </li><li>  Returns an error message when no PGM data is set.  "NA:DATA NOT READY" </li><li>  Specify the program number as a value between 1 and x, where x is the maximum number (i.e., slot number) specified by the stored program. </li><li>  "Temperature-start-setting" is set as follows.  <br> When the temperature start setting is disabled: "TEMPOFF"  <br>  When the temperature start setting is a measured value: "TEMPPV"   <br> When the temperature start setting is a set value: "TEMPSV" </li><li>  "Humidity-start-setting" is set as follows.  <br> When the humidity start setting is disabled: "HUMIOFF"  <br> When the humidity start setting is a measured value: "HUMIPV"  <br>  When the humidity start setting is a set value: "HUMISV" </li><li>  "Temperature-warning-upper-limit-absolute-value" and "temperature-warning-lower-limit-absolute-value" are real number expressions. </li><li> "Humidity-warning-upper-limit-absolute-value" and "humidity-warning-lower-limit-absolute-value" are integer expressions. (These are omitted for temperature-only chambers.) </li><li>  The temperature set point of the temperature start setting is set with the same format as the temperature set point. (This is omitted when the temperature start setting is "TEMPOFF" or "TEMPPV".) </li><li>  The humidity set point of the humidity start setting is set with the same format as the humidity set point. (This is omitted when the humidity start setting is "HUMIOFF" or "HUMIPV".) </li></ul> |


**Remote program operation state monitor**

| Main command | Option command |  Detailed Descriptions    |
|------|------|-------------------------|
| RUN PRGM MON? | - | *Description:* Returns the operation state of the remote program operation being executed. <br> *Monitor command example:* "RUN PRGM MON?" <br> *Response data format:* "data-count, set-temperature [,set-humidity], remaining-time, remaining-repeat-cycles" <br> *Response example:* "3, 60.0, 10, 01:35, 1" <ul><li> When a remote program is not operating, "NA:CHB NOT READY" is returned. (Program operation is an exception to this monitor command.) </li><li> "Set-temperature" is a valid real number expression to the first decimal place. </li><li>  "Set-humidity" is an integer expression. </li><li>  "Set-humidity" is omitted for temperature-only chambers. </li><li>  When humidity control is disabled, "humidity-set-point" is set to "OFF". *Example:* 1, 23.0, OFF, 00:00, 1 </li><li> "Remaining-repeat-cycles" is currently not used. ("1" is set as a dummy value.) </li></ul> |


**Remote program data monitor**

| Main command | Option command | Detailed Descriptions   |
|------|------|-------------------------|
| RUN PRGM? | - | *Description:* Returns the setting data of the remote program operation being executed. <br> *Monitor command example:* "RUN PRGM?" <br> *Response data format:* "start-temperature-setting endpoint-temperature-setting [start-humidity-setting endpoint-humidity-setting] time-setting refrigerator-setting [time-signal-setting]" <br> *Response example:* "TEMP25.0 GOTEMP60.0 HUMI65 GOHUMI10 TIME2:00 REF9" <ul><li> When a remote program is not operating, the setting of the previously performed remote program operation is returned. (Program operation is an exception to this monitor command.) </li><li> "Start-temperature-setting" and "endpoint-temperature-setting" are valid real number expressions to the first decimal place.</li><li>  "Start-humidity-setting" and "endpoint-humidity-setting" are integer expressions. </li><li>  "Time-setting" is in the format "hour:minute" (variable length). </li><li> "Start-humidity-setting" and "endpoint-humidity-setting" are omitted for temperature-only chambers. </li><li> When humidity control is disabled, "humidity-set-point" is set to "OFF". </li><li> "Refrigerator-setting" has the same response as "SET?". </li><li> "Time-signal-setting" is omitted when there is no time signal set to "ON"  </li></ul> |

**Chamber automatic inspection of system information**

The command for automatic inspection of system information (AIS) comes with several optional parameters to specifically probe and list information of the right component. The optional parameter "UNIT" can probe and list the number of refrigerator(s) and their type installed. The "TEMP" parameter lists the temperature of the refrigerator circuit. Additional parameters are: "ELV", "FREQ", "REF", "VER", "PRESS". The following table outlines the use of the "AIS" command and its parameters. 

| Main command | Option | Parameter  |  Detailed Descriptions     |
|--------|-----|---------|--------------------------------|
| AIS?   |     | UNIT | *Description:* Returns the refrigerator installation information. <br> *Monitor command example:* "AIS?, UNIT" <br> *Response data format:* "Number of units installed, type of refrigerator No. 1, type of refrigerator No. 2, type of refrigerator No. 3, type of refrigerator No. 4" <br> *Response example:* "3, 20, 21, 0, 0" <ul><li> Each number is associated with the refrigerator type. Example: "0" means no refrigerator installed; "1" type "Z" is installed. The following list provides example of the type of refrigerator installed: ("1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", etc.) = ("Z", "T", "M", "J", "K", "L", "E", "F", "N", "P", "Q", "G", "H", etc.) </li></ul> |
|        |  1  | TEMP | *Description:* Returns the temperature of the refrigerator circuit number. <br> *Monitor command example:* "AIS?, 1, TEMP" <br> *Response data format:* "refrigeration circuit temperature 1, refrigeration circuit temperature 2, refrigeration circuit temperature 3, refrigeration circuit temperature 4, refrigeration circuit temperature 5" <br> *Response example:* "0.0,-106.3,0.0,999.9,999.9" <ul><li> *Note:* Invalid temperature (unmounted temperature or burnout) will be set to a fixed value (999.9 &deg;C). </li></ul> |
|        |  ALL  | TEMP | *Description:* Returns the temperature of all the refrigerator circuit number(s). <br> *Monitor command example:* "AIS?, ALL, TEMP" <br> *Response data format:* "refrigeration circuit temperature 1, refrigeration circuit temperature 2, refrigeration circuit temperature 3, refrigeration circuit temperature 4, refrigeration circuit temperature 5", etc. <br> *Response example:* "returns specifications of all refrigerator circuits. The number of refrigerator circuit may be used to probe the configuration. | 
|        |  1  | ELV | *Description:* Returns the ELV pulse set point value for controlling the refrigerator. <br> *Monitor command example:* "AIS?, 1, ELV" <br> *Response data format:* "Main circuit control ELV setpoint" <br> *Response example:* "200" <ul><li> When the refrigerator number is set to "ALL", the ELV pulse setpoints for four refrigerators are returned. *Monitor command example:* "AIS?, ALL, ELV". *Response example:* "200,200,-1,-1"  </li></ul> |
|        |  1  | FREQ | *Description:* Returns the frequency output value for the inverter board control for refrigerator control . <br> *Monitor command example:* "AIS?, 1, FREQ" <br> *Response data format:* "Frequency output value" <br> *Response example:* "80.0" <ul><li> If there is no frequency output value to respond (i.e., the inverter board is not installed), the response value will be "-99.9". </li><li> The response value is the actual measured value output by the inverter board and is real data (1 decimal place). </li><li> When the refrigerator number is set to "ALL", the frequency output value of four refrigerators is returned. *Monitor command example:* "AIS?, ALL, FREQ". *Response example:* "80.0,50.0,-99.9,-99.9" </li></ul> |
|        |  1  | REF | *Description:* Returns the refrigerator type, refrigerator circuit temperature, ELV pulse setpoint, and frequency output value of the specified refrigerator. <br> *Monitor command example:* "AIS?, 1, REF" <br> *Response data format:* "`By refrigerator type, refrigeration circuit temperature 1, refrigeration circuit temperature 2, refrigeration circuit temperature 3, refrigeration circuit temperature 4, refrigeration circuit temperature 5," <br> *Response example:* "20,0.0,-106.3,0.0,999.9,999.9,200,-99.9" <ul><li> The specifications of each response value are the same as the response when the above parameters are specified. </li><li> When a refrigerator that is not installed is specified, the response will be "0, 999.9, 999.9, 999.9, 999.9, -1, -99.9". </li><li> When the refrigerator number is set to "ALL", information for four refrigerators will be returned. *Monitor command example:* "AIS?, ALL, REF" The response will consist a list for each refrigerator. </li></ul> |
|        |     | VER | *Description:* Returns the version compatible with the automatic inspection system. <br> *Monitor command example:* "AIS?, VER" <br> *Response data format:* "Version number" <br> *Response example:* "1" <ul><li> In the future, the inspection system version will be updated according to the new refrigerator unit and the revision of the inspection system specifications. Every time a revision occurs that requires a matching GL version, the version is updated as 1, 2, 3, ... </li></ul> |
|        |  1  | PRESS | *Description:* Returns the pressure for the refrigerator circuit. <br> *Monitor command example:* "AIS?, 1, PRESS" <br> *Response data format:* "refrigeration circuit pressure 1, refrigeration circuit pressure 2, refrigeration circuit pressure 3, refrigeration circuit pressure 4, refrigeration circuit pressure 5" For details, see the "Freezing temperature and pressure information by freezing unit" sheet. <br> *Response example:* "-0.231,9.999,9.999,9.999,9.999" <ul><li>  Refrigerator is specified from 1 to 4. Each pressure is real data containing three significant figures. An invalid value is given in 9.999 MPaG. </li><li>  When the refrigerator number is set to "ALL", pressure information for four refrigerators will be returned. *Monitor command example:* "AIS?, ALL, PRES" </li></ul> |

**Equipment setting monitor** 


| Main command | Option command | Detailed Descriptions   |
|------|------|-------------------------|
| EQUIMON? | REF | *Description:* Returns the effective refrigerator setpoint information. <br> *Monitor command example:* "EQUIMON?, REF" or "EQUI MON?, REF" <br> *Response data format:* "refrigerator mode [, refrigerator 1 manual setpoint] [, refrigerator 2 manual setpoint] [, refrigerator 3 manual setpoint] [, refrigerator 4 manual setpoint]" <br> *Response example:* "AUTO" <ul><li> When refrigerator is set in manual mode, the response will be "MANU, 1, 2, 0, 0". <br> For automatic setting, the response is "AUTO". <br> For manual setting setting, the response is "MANU"  </li></ul> |
|    | FAN | *Description:* Returns the active air circulator setpoint information. <br> *Monitor command example:* "EQUIMON?, FAN" <br> *Response data format:* "airflow setpoint" <br> *Response example:* "2" <ul><li> The response will be as follows: <br> 25% setting: "1" <br> 50% setting: "2" <br> 85% setting: "3" <br> 100% setting: "4" <br> If the option is not installed, an error message is returned with: "NA: INVALID REQ"   </li></ul>  |
|    | AUXHUMI | *Description:* Returns the active auxiliary humidification setpoint. <br> *Monitor command example:* "EQUIMON?, AUXHUMI" <br> *Response data format:* "Auxiliary humidification setpoint" <br> *Response example:* "2" <ul><li> The response will be as follows: <br> Automatic setting "9" <br> Manual setting (OFF) "0" <br> Manual setting (1) "1" <br>  Manual setting (2) "2" <br>  Manual setting (3) "3" <br>  Manual setting (4) "4" and so on through 8 <br> If the option is not installed, an error message is returned with: "NA: INVALID REQ"  </li></ul> |


## 3.3 Setting Command Details 

Setting commands have the following command syntax and format:

*address*,main-command[,option-parameter],setting-data 

Quotation marks (" ") used in the sample commands outlined in the description column are to highlight the actual commands issued to the GL controller; spaces within the commands are for readability as well as for normal text printing (allowing word wrapping) on this page. **_Note:_** Some commands may not be accepted depending on the chamber. See Table 3.11 Reception for details. In constant operation only constant setup No. 1 is specified. 

**Date setting**

**_Note:_** The DATE set command is currently disabled.  

| Main command | Option parameter | Transmission data   |  Detailed Descriptions     |
|--------|-------|----------|--------------------------------|
| DATE | - |    Date data | *Description:* Set the date <br> *Transmission data format:* "Year.Month/Day" <br> *Setting command example:* "DATE, 25.08/04" <ul><li> Enter 07 to 49 for the year. </li><li>  You can also use the old-specification method of entering single-digit numerical values. </li><li> The command is accepted even when ".Day" of the old specification is added. (The day specification is ignored.) </li><li> When the chamber is in the following states, "NA:CHB NOT READY" is returned. <br> -Program operating (including cancel and hold) <br> -Timer set <br> -Recording sampling log <br> -Recording external memory  </li></ul> |

**Time setting**

**_Note:_** The TIME set command is currently disabled.  

| Main command | Option parameter | Transmission data   |  Detailed Descriptions     |
|--------|-------|----------|--------------------------------|
| TIME | - |    Time data | *Description:* Sets the time. <br> *Transmission data format:* "Hour:Minute:Second" <br> *Setting command example:* "TIME, 18:00:00" <ul><li> The time is expressed in 24-hour format. </li><li> When the chamber is in the following states, "NA:CHB NOT READY" is returned. <br> -Program operating (including cancel and hold) <br> -Timer set <br> -Recording sampling log <br> -Recording external memory  </li></ul> |


**Interrupt mask setting**

| Main command | Option parameter | Transmission data   | Detailed Descriptions     |
|--------|-------|----------|--------------------------------|
| MASK   | -    |Mask data | *Description:* Sets the interrupt mask. <br> *Transmission data format:* "SRQ1 SRQ2 SRQ3 SRQ4 SRQ5 SRQ6 SRQ7 SRQ8" <ul><li> SRQ1: Not used </li></ul> <ul><li> SRQ2: When an alarm occurs on the chamber, 1 is set. </li></ul> <ul><li> SRQ3: When a single-step operation ends in remote program mode, 1 is set. </li></ul> <ul><li> SRQ4: When the state transitions from power off to operation, or vice versa, 1 is set. </li></ul> <ul><li> SRQ5:	Not used </li></ul> <ul><li> SRQ6: Not used </li></ul> <ul><li> SRQ7: Reserved with the SRQ function for GPIB communication </li></ul> <ul><li> SRQ8: Not used. </li></ul> *Setting command example:* "MASK, 01000000" <ul><li> By using this command to set an interrupt mask, the SRQ status is set when an event is allocated to the above SRQ, thereby enabling confirmation of an event with the "SRQ?" monitor command. (When using the GPIB network, an SRQ interrupt is generated.) </li><li> Setting this to "1" allows setting to the SRQ status. </li></ul> |

**SRQ status setting**

| Main command | Option parameter | Transmission data   | Detailed Descriptions    |
|--------|-------|----------|--------------------------------|
| SRQ | - |  Reset command | *Description:* Clears the SRQ status. <br> *Transmission data format:* "Reset command" <br> *Setting command example:* "SRQ,RESET" |

**Timer writing**

| Main command | Option parameter | Transmission data   | Detailed Descriptions   |
|--------|-------|----------|--------------------------------|
| TIMER WRITE | No. 0 |  Timer data | *Description:* Edits the quick timer. <br> *Transmission data format:* "start-time, operation-mode" or "start-time, stop-mode" <br> *Setting command example:* "TIMER WRITE, NO0, 10:00, CONSTANT" <ul><li> Use "start-time" to set the time in "hour:minute" format until the timer starts after the timer is set to "ON". </li><li> Set the time from 0:01 to 9999:59. </li><li> For details about operation mode and stop mode, see Table 3.7 and Table 3.8. </li><li> When the quick timer is set, "NA:CHB NOT READY" is returned. </li></ul>  |
|  | No. 1 |  Timer data | *Description:* Edits the start timer. <br> *Transmission data format:* "start-mode, operation-mode" <br> *Setting command example:* "TIMER WRITE, NO1, MODE1, 25.10/04, 10:00, CONSTANT" <ul><li> For details about start mode and operation mode, see Table 3.6 and Table 3.7. </li><li> When the start timer is set, "NA:CHB NOT READY" is returned. </li></ul>  |
|  | No. 2 | Timer data | *Description:* Edits the end timer. <br> *Transmission data format:* "start-mode, stop-mode" <br> *Setting command example:* "TIMER WRITE, NO2, MODE2, SAT, 10:00, OFF" <ul><li> For details about start mode and stop mode, see Table 3.6 and Table 3.8. </li><li> When the quick timer is set, "NA:CHB NOT READY" is returned. </li></ul>  |

*Note:* The timer setpoint will be saved, but the timer will not be in reservation state. To set the timer to reservation state, the "TIMER" command is required. If the timer to be written to is in a reserved state, the change request will not be accepted; an error will occur. Error message: "NA: CHB NOT READY". You can set each timer (quick timer, start timer, end timer) regardless of the timer number. Even if a different timer is registered, a timer will be set. 

Table 3.6 Start mode details 

| Setting | Response data display | Response example |
|----------|----------------------------|-----------------|
| First execution mode | "MODE 1, start-date, start-time" | "MODE 1, 25.03/04, 10:00" |
| Weekly execution mode | "MODE 2, start-day, start-time" | "MODE 2, SAT, 23:00" |
| Daily execution mode | "MODE 3, start-time" | "MODE 3, 0:00" | 


The start days are expressed as follows. Monday: "MON"; Tuesday: "TUE" ; Wednesday: "WED"; Thursday: "THU"; Friday: "FRI"; Saturday: "SAT"; Sunday: "SUN".

To include or specify multiple days in the expression, insert a separator (i.e., slash) in between the specified days. For example, the following expression specifies Monday and Saturday: "MODE2,MON/SAT,2300". 


Table 3.7 Operation mode details 

| Setting | Response data display | Response example | 
|----------|----------------------------|------------------|
| Program operation | "RUN, program-number,step-number" | "RUN,RAM:1,STEP1" |
| Constant operation (No. 1) | "CONSTANT" | "CONSTANT"  |

**_Note:_** The program numbers are expressed as follows: "RAM:1" to "RAM:xx", where x is the slot number of the program stored on the GL Controller System. 

Table 3.8 Stop mode details 

| Setting | Response data display | Response example | 
|----------|----------------------------|------------------|
| All operation stopped | "STANDBY" | "STANDBY" |
| Panel power off | "OFF" | "OFF" | 

**Timer deletion**

| Main command | Option parameter | Transmission data   |  Detailed Descriptions     |
|--------|-------|----------|--------------------------------|
| TIMER ERASE | NO0 |  - | *Description:* Deletes the specified timer setting. <br> *Transmission data format:* - <br> *Setting command example:* "TIMER ERASE, NO0" <ul><li> When there is no setting data in the specified timer, "NA:DATA NOT READY" is returned. </li></ul> |
|             | NO1 |  - | *Description:* Deletes the specified timer setting. <br> *Transmission data format:* - <br> *Setting command example:* "TIMER ERASE, NO1" <ul><li> When there is no setting data in the specified timer, "NA:DATA NOT READY" is returned. </li></ul> |
|             | NO2 |  - | *Description:* Deletes the specified timer setting. <br> *Transmission data format:* - <br> *Setting command example:* "TIMER ERASE, NO2" <ul><li> When there is no setting data in the specified timer, "NA:DATA NOT READY" is returned. </li></ul> |
|             | NO0 <br> NO1 <br> NO2 |  - | *Description:* Deletes the specified timer setting. <br> *Transmission data format:* - <br> *Setting command example:* "TIMER ERASE, NO0,NO1,NO2" <ul><li> When there is no setting data in the specified timer, "NA:DATA NOT READY" is returned. </li></ul> |

**Valid timer setting**

| Main command | Option parameter | Transmission data   |  Detailed Descriptions    |
|--------|-------|----------|--------------------------------|
| TIMER | ON | Timer number | *Description:* Disables the specified timer. <br> *Transmission data format:* "timer-number" <br> *Setting command example:* "TIMER, ON, 1" <ul><li> Enter 0 to 2 for the timer number. <br> 0: Quick timer <br> 1: Start timer <br> 2: End timer </li><li> When there is no setting data in the specified timer, "NA:DATA NOT READY" is returned. </li><li> When the specified timer is set to "ON", "NA:CHB NOT READY" is returned. </li></ul> |
|  | OFF | Timer number | *Description:* Enables the specified timer. <br> *Transmission data format:* "timer-number" <br> *Setting command example:* "TIMER,OFF,2" <ul><li> Enter 0 to 2 for the timer number. <br> 0: Quick timer <br> 1: Start timer <br> 2: End timer </li><li> When there is no setting data in the specified timer, "NA:DATA NOT READY" is returned. </li></ul> |

**Key protection setting**

| Main command | Option parameter | Transmission data   |  Detailed Descriptions    |
|--------|-------|----------|--------------------------------|
| KEY PROTECT | - | ON | *Description:* Turn on key protection <br> *Transmission data format:* "ON" <br> *Setting command example:* "KEYPROTECT, ON" <ul><li> When the panel power is off, "NA:CHB NOT READY" is returned. </li><li> Setting change protection and operation protection can be set separately. </li><li> Remote setting protection cannot be operated through communication. </li></ul> |
|             | - | OFF  | *Description:* Turn off key protection <br> *Transmission data format:* "OFF" <br> *Setting command example:* "KEYPROTECT, OFF" <ul><li> Processing is accepted even when the panel power supply is OFF. </li></ul> |

**_Note:_** "KEYPROTECT" and "KEY PROTECT" commands are equivalent. By specifying "ON" or "OFF", the change of setting protection and the operation protection are both turned ON/OFF, accordingly.  

**Power ON/OFF**

| Main command | Option parameter | Transmission data   | Detailed Descriptions   |
|--------|-------|----------|--------------------------------|
| POWER | - | ON | *Description:* Turns on the panel power and starts constant operation (No. 1). <br> *Transmission data format:* "ON" <br> *Setting command example:* "POWER, ON" *Response example:* "OK: POWER,ON" **_Note:_** Time signals associated with constant No. 1 operation will also be turned on. |
|       | - | OFF | *Description:* Stops operation and turns off the panel power.  <br> *Transmission data format:* "OFF" <br> *Setting command example:* "POWER, OFF" *Response example:* "POWER,OFF" Constant No. 1 which was started by the ON operation will be turned off. |

**Temperature settings**

| Main command | Option parameter | Transmission data   | Detailed Descriptions   |
|--------|-------|----------|--------------------------------|
| TEMP | - | S set point | *Description:* Changes the temperature set point in constant mode (No. 1). <br> *Transmission data format:* "S-set-point" <br> *Setting command example:* "TEMP, S23.0" <ul><li> Enter a value from the temperature lower limit alarm value to the temperature upper limit alarm value. </li><li> The value is a valid number to the first decimal place. All other digits are ignored. </li></ul> |
|      | - | H set point | *Description:* Changes the temperature upper limit alarm value. <br> *Transmission data format:* "H-set-point" <br> *Setting command example:* "TEMP, H100.0" <ul><li> Enter a value from the temperature set point in constant mode (No. 1) to the set temperature upper limit. </li><li> The value is a valid number to the first decimal place. All other digits are ignored. </li></ul> |
|      | - | L set point | *Description:* Changes the temperature lower limit alarm value. <br> *Transmission data format:* "L-set-point" <br> *Setting command example:* "TEMP, L-40.0" <ul><li> Enter a value from the set temperature lower limit to the temperature set point in constant mode (No. 1). </li><li> The value is a valid number to the first decimal place. All other digits are ignored. </li></ul> |
|      | - | S set point <br> H set point <br> L set point | *Description:* Changes the temperature set point in constant mode (No. 1), temperature upper limit alarm value, and temperature lower limit alarm value together. <br> *Transmission data format:* "S-set-point H-set-point L-set-point" <br> *Setting command example:* "TEMP, S23.0 H100.0 L-40.0" |

**Humidity settings**

| Main command | Option parameter | Transmission data   |  Detailed Descriptions    |
|--------|-------|----------|--------------------------------|
| HUMI | - | S set point | *Description:* Changes the humidity set point in constant mode (No. 1). <br> *Transmission data format:* "S-set-point" <br> *Setting command example:* "HUMI,S85" <ul><li> Returns "NA:INVALID REQ" for temperature-only chambers. </li><li> Enter a value from the humidity lower limit alarm value to the humidity upper limit alarm value. </li><li> This value is treated as an integer value; digits after the decimal place are ignored. </li><li> To disable humidity control, describe this as "HUMI,SOFF". </li></ul> |
|      | - | H set point | *Description:* Changes the humidity upper limit alarm value. <br> *Transmission data format:* "H-set-point" <br> *Setting command example:* "HUMI, H100" <ul><li> Returns "NA:INVALID REQ" for temperature-only chambers. </li><li> Enter a value from the humidity set point in constant mode (No. 1) to the set humidity upper limit. </li><li> This value is treated as an integer value; digits after the decimal place are ignored.  </li></ul> |
|      | - | L set point | *Description:* Changes the humidity lower limit alarm value. <br> *Transmission data format:* "L-set-point" <br> *Setting command example:* "HUMI, L0" <ul><li> Returns "NA:INVALID REQ" for temperature-only chambers. </li><li> Enter a value from the set humidity lower limit to the humidity set point in constant mode (No. 1). </li><li> This value is treated as an integer value. (Digits after the decimal place are ignored.)  </li></ul> |
|      | - | S set point <br> H set point <br> L set point | *Description:* Changes the humidity set point in constant mode (No. 1), humidity upper limit alarm value, and humidity lower limit alarm value together. <br> *Transmission data format:* "S-set-point H-set-point L-set-point" <br> *Setting command example:* "HUMI, S23 H100 L0" <ul><li> Returns "NA:INVALID REQ" for temperature-only chambers. </li></ul> |

**Refrigerator settings**

| Main command | Option parameter | Transmission data   |  Detailed Descriptions    |
|--------|-------|----------|--------------------------------|
| SET | - | set point | *Description:* Changes the refrigeration capacity set point in constant mode (No. 1). <br> *Transmission data format:* "REF-set-point" <br> *Setting command example:* "SET, REF9" <ul><li> Enter 0 to 9 for the set point. <br> -Set point 0: Manual	OFF (Stop) <br> -Set point 1 to 2: Manual 25% (Output: Small) <br> -Set point 3 to 4: Manual 50% (Output: Medium) <br> -Set point 4 to 5 Manual 75% <br> -Set point 7 to 8: Manual 100% (Max. Output) <br> -Set point 9: Auto <br><br> “SET, REF0” : Set point =0 , “OFF” <br> “SET, REF1” or “SET, REF2” = 25% <br> “SET, REF3” or “SET, REF4” = 50% <br> “SET, REF5” or “SET, REF6” = 75% <br> “SET, REF7” or “SET, REF8” = 100% <br> “SET, REF9” = AUTOprgm run, </li></ul> |

**Relay or Time Signal settings**

| Main command | Option parameter | Transmission data   |  Detailed Descriptions   |
|-------|-------|----------|--------------------------------|
| RELAY | ON | Relay number | *Description:* Enables the relay set point in constant mode (No. 1). <br> *Transmission data format:* "relay-number [, relay-number][, relay-number]..." <br> *Setting command example:* "RELAY,ON,1,2" <ul><li> Returns "NA:INVALID REQ" for a chamber not equipped with a relay (time signal). </li></ul> |
|       | OFF | Relay number | *Description:* Disables the relay set point in constant mode (No. 1). <br> *Transmission data format:* "relay-number [, relay-number][, relay-number]..." <br> *Setting command example:* "RELAY,OFF,1,2" <ul><li> Returns "NA:INVALID REQ" for a chamber not equipped with a relay (time signal). </li></ul> |

**Program operation control**

| Main command | Option parameter | Transmission data   |  Detailed Descriptions   |
|-------|-------|----------|--------------------------------|
| PRGM | RUN | program number, <br> step number | *Description:* Starts the specified program number (identified by slot number). <br> *Transmission data format:* "program-number, start-step-number" <br> *Setting command example:* "PRGM, RUN, RAM:1, STEP1" <ul><li> Specify the program number (slot number) as RAM:xx, where x is the slot number of the program in question. </li><li> Returns "NA:DATA NOT READY" when the specified slot number (program number) is not available. </li><li> Returns "NA:DATA NOT READY" when the specified step is not available. </li></ul> |
|     | PAUSE | - | *Description:* Pauses the program operation that is operating. <br> *Transmission data format:* - <br> *Setting command example:* "PRGM, PAUSE" <ul><li> When a program is not in operation, including remote program operation, "NA:CHB NOT READY" is returned. </li><li> When program operation ends (hold), "NA:CHB NOT READY" is returned. </li></ul> |
|     | CONTINUE | - | *Description:* Restarts the paused program operation. <br> *Transmission data format:* - <br> *Setting command example:* "PRGM, CONTINUE" <ul><li> When a program is not paused, including remote program operation, "NA:CHB NOT READY" is returned. </li></ul> |
|     | ADVANCE | - | *Description:* Ends the step that is operating and operates the next step. <br> *Transmission data format:* - <br> *Setting command example:* "PRGM, ADVANCE" <ul><li> When a program is not operating, "NA:CHB NOT READY" is returned. </li><li> When program operation ends (hold), "NA:CHB NOT READY" is returned. </li></ul> |
|     | END | Condition after <br> program ends | *Description:* Ends program operation that is operating at that point, and migrates operation according to the specified end condition. <br> *Transmission data format:* "end-condition" <br> *Setting command example:* "PRGM, END, HOLD" <ul><li> When a program is not in operation, including remote program operation, "NA:CHB NOT READY" is returned. </li><li> "End-condition" is described as follows. <br> Hold the final settings after the program ends: "END,HOLD" <br> Perform constant operation (No. 1) after the program ends: "END,CONST" <br> Turn off the panel power after the program ends: "END, OFF" <br> Stop operation after the program ends: "END, STANDBY" </li></ul> |

**Operation mode setting**

| Main command | Option parameter | Transmission data   |  Detailed Descriptions    |
|-------|-------|----------|--------------------------------|
| MODE  | - | OFF | *Description:* Change the operation state to a specified state (OFF). <br> *Transmission data format:* "OFF" <br> *Setting command example:* "MODE, OFF" |
|   | - | STANDBY | *Description:* Change the operation state to standby state. <br> *Transmission data format:* "STANDBY" <br> *Setting command example:* "MODE, STANDBY"  |
|   | - | CONSTANT, No. | *Description:* Change the operation state to a specified constant operating state. <br> *Transmission data format:* "CONSTANT, Number" <br> *Setting command example:* "MODE, CONSTANT, 1" <ul><li> Constant 1, 2 or 3 can be specified to start the operating state. To start COSNTANT 2 mode, issue: "MODE, CONSTANT, 2" </li></ul> <ul><li> If the Constant number is left out, CONSTANT 1 will be selected as the operating mode. </li></ul> </li></ul> <ul><li> Constant 1, 2 or 3 is available only when it is enabled. </li></ul> |
|   | - | RUN, No. | *Description:* Change the operation state to a specified program operating state. <br> *Transmission data format:* "RUN program number" <br> *Setting command example:* "MODE, RUN1" <ul><li> If the specified program number is not on the system (i.e., created and stored on the system), an error message will occur. Error message: "NA: DATA NOT READY" </li></ul> |

**Constant operation setting**

The "CONSTANT SET" command has the ability to control all three Constant setup modes, namely, Constant 1, 2, and 3. With that, it is more advantageous than the "TEMP,S/H/L setpoint" (or "HUMI,S/H/L setpoint") command, where by default it affects only Constant 1. In addition, the "CONSTANT SET" command can control other optional devices, such as relay, fan, dehumidification, ref, etc. The following table outlines how the "CONSTANT SET" command is used.   

| Main command | Option parameter | Transmission data   |  Detailed Descriptions    |
|--------|-------|---------|--------------------------------|
| CONSTANT SET | No., TEMP | S set point | *Description:* Change fixed value mode of temperature setting. <br> *Transmission data format:* "temperature setting value" <br> *Setting command example:* "CONSTANT SET, 1, TEMP, 50.0" <ul><li> This command is equivalent to: "TEMP, S50.0" which applies temperature setpoint value for Constant 1. </li></ul><ul><li> No. in the option parameter part can take a value 1, 2, or 3 in reference to Constant 1, 2, or 3. This option parameter can be omitted; e.g., "CONSTANT SET, TEMP, 50.0" affects Constant 1 by default. For Constant 2 or 3, the Constant number must be specified. </li></ul> |
|              | No., HTEMP | H set point | *Description:* Change fixed value mode of the absolute upper temperature alarm value. <br> *Transmission data format:* "temperature setting value" <br> *Setting command example:* "CONSTANT SET, 1, HTEMP, 90.0" <ul><li> This command is equivalent to: "TEMP, H90.0" which applies upper temperature setpoint alarm value for Constant 1. </li></ul><ul><li> No. in the option parameter part can take a value 1, 2, or 3 in reference to Constant 1, 2, or 3. </li></ul> |
|              | No., LTEMP | L set point | *Description:* Change fixed value mode of the absolute lower temperature alarm value. <br> *Transmission data format:* "temperature setting value" <br> *Setting command example:* "CONSTANT SET, 1, LTEMP, -5.0" <ul><li> This command is equivalent to: "TEMP, L-5.0" which applies lower temperature setpoint alarm value for Constant 1. </li></ul><ul><li> No. in the option parameter part can take a value 1, 2, or 3 in reference to Constant 1, 2, or 3. </li></ul> |
|              | No., HUMI | S set point | *Description:* Change fixed value mode of humidity setpoint. <br> *Transmission data format:* "temperature setting value" <br> *Setting command example:* "CONSTANT SET, 1, HUMI, 50" <ul><li> This command is equivalent to: "HUMI, S50" which applies upper temperature setpoint alarm value for Constant 1. </li></ul><ul><li> No. in the option parameter part can take a value 1, 2, or 3 in reference to Constant 1, 2, or 3. </li></ul> <ul><li> Returns "NA:INVALID REQ" for temperature-only chambers. </li></ul> |
|              | No., HHUMI | H set point | *Description:* Change fixed value mode of the absolute upper humidity limit alarm value. <br> *Transmission data format:* "temperature setting value" <br> *Setting command example:* "CONSTANT SET, 1, HHUMI, 50" <ul><li> This command is equivalent to: "HUMI, H50" which applies lower temperature setpoint alarm value for Constant 1. </li></ul><ul><li> No. in the option parameter part can take a value 1, 2, or 3 in reference to Constant 1, 2, or 3. </li></ul><ul><li> Returns "NA:INVALID REQ" for temperature-only chambers. </li></ul> |
|              | No., LHUMI | L set point | *Description:* Change fixed value mode of the absolute lower humidity limit alarm value. <br> *Transmission data format:* "temperature setting value" <br> *Setting command example:* "CONSTANT SET, 1, LHUMI, 0" <ul><li> This command is equivalent to: "HUMI, L0" which applies upper humidity setpoint alarm value for Constant 1. </li></ul><ul><li> No. in the option parameter part can take a value 1, 2, or 3 in reference to Constant 1, 2, or 3. </li></ul><ul><li> Returns "NA:INVALID REQ" for temperature-only chambers. </li></ul> |
|              | No., RELAY | ON, No. | *Description:* Change the time signal setpoint in constant mode (set to ON). <br> *Transmission data format:* "relay number [, relay number] [, relay number]..." <br> *Setting command example:* "CONSTANT SET, 1, RELAY, ON, 1" <ul><li> No. in the option parameter part can take a value 1, 2, or 3 in reference to Constant 1, 2, or 3. No. in the transmission data represents relay number. Option channels can be specified. </li></ul> |
|              | No., RELAY | OFF, No. | *Description:* Change the time signal setpoint in constant mode (set to ON). <br> *Transmission data format:* "relay number [, relay number] [, relay number]..." <br> *Setting command example:* "CONSTANT SET, 1, RELAY, ON, 1" <ul><li> No. in the option parameter part can take a value 1, 2, or 3 in reference to Constant 1, 2, or 3. No. in the transmission data represents relay number. Option channels can be specified.  </li></ul> |
|              | No., REF | REF setpoint | *Description:* Change the fixed value mode of the refrigerator setpoint. <br> *Transmission data format:* "REF, refrigerator setpoint" <br> *Setting command example:* "CONSTANT SET, 1, REF, REF9" <ul><li> The No. in the option parameter part can take a value 1, 2, or 3 in reference to Constant 1, 2, or 3. </li></ul><ul><li> Setting range for the refrigerator is from 0 to 9. </li></ul> |
|              | No., REFSET | REFSET setpoint | *Description:* Change the fixed value mode of the refrigerator setpoint (detailed specifications). <br> *Transmission data format:* "REFSET, refrigerator setpoint" <br> *Setting command example:* "CONSTANT SET, 1, RESET, ##", where "##" is the setpoint decimal value. <ul><li> No. in the option parameter part can take a value 1, 2, or 3 in reference to Constant 1, 2, or 3. </li></ul><ul><li> For number definitions, refer to "Appendix 9. refrigerator setpoint setting Command Details (DETAL Specifications)". The standard construction has a maximum of three refrigerators (refrigerator 4 is for custom specifications). Settings for refrigerators that are not installed are ignored.  </li></ul> |
|              | No., FAN | FAN, airflow setpoint | *Description:* Change the fixed value mode of the air circulator airflow setting. <br> *Transmission data format:* "FAN, air circulator airflow setpoint" <br> *Setting command example:* "CONSTANT SET, 1, FAN, 2". <ul><li> No. in the option parameter part can take a value 1, 2, or 3 in reference to Constant 1, 2, or 3. </li></ul><ul><li> The setting range is from 1 to 4. The following value specifies the different setting of this range: setpoint 1: 25%; setpoint 2: 50%; setpoint 3: 75%; setpoint 4: 100%. </li></ul><ul><li> If the air circulator airflow control option is not installed, an error message will occur. Error message: "NA: INVALID REQ" </li></ul> |
|              | No., DEHUMI | DEHUMI, dehumidifier setpoint | *Description:* Change the fixed value mode of the dehumidifier setpoint. <br> *Transmission data format:* "DEHUMI, dehumidifier setpoint" <br> *Setting command example:* "CONSTANT SET, 1, DEHUMI, 1". <ul><li> No. in the option parameter part can take a value 1, 2, or 3 in reference to Constant 1, 2, or 3. The setting range is from 0 to 2.9. When "9" is specified, automatic setting will take effect. When "0" to "2" is specified, manual setting is required. Three setpoints occur as follows: 0:OFF; 1: Half capacity; 2: Full capacity. </li></ul><ul><li> If the dehumidifier control option is not installed, an error message will occur. Error message: "NA: INVALID REQ" </li></ul> |
|              | No., AUXHUMI | AUXHUMI, Auxiliary humi setpoint | *Description:* Change the fixed value mode of the auxiliary setpoint. <br> *Transmission data format:* "AUXHUMI, auxiliary humidifier setpoint" <br> *Setting command example:* "CONSTANT SET, 1, AUXHUMI, 3". <ul><li> No. in the option parameter part can take a value 1, 2, or 3 in reference to Constant 1, 2, or 3. The setting range is from 0 to 9. When "9" is specified, automatic setting will take effect. When "0" to "8" is specified, manual setting is required. The following outlines the different settings: Setpoint 1-8: Rank 1-8. The setting range is variable depending on the manufacturer's maintenance settings (1-8). </li></ul><ul><li> If the auxiliary humidifier control option is not installed, an error message will occur. Error message: "NA: INVALID REQ" </li></ul> |

**_Note:_** The Constant No. (1, 2, 3) in the option parameter field can be omitted in the above commands. If omitted, Constant No. 1 is specified by default. 


**Program editing** 

| Main command | Option parameter | Transmission data   |  Detailed Descriptions   |
|-------|-------|----------|--------------------------------|
| PRGM DATA WRITE | PGM program slot number | Edit data | *Description:* Edits the program data and instructions. <br> *Transmission data format:* See Table 3.9 <br> *Setting command example:* <br> "PRGM DATA WRITE, PGM1, EDIT START" <br> "PRGM DATA WRITE, PGM1, STEP1, TEMP10.0, TIME1:00" <br> "PRGM DATA WRITE, PGM1, STEP2, HUMI100, TIME1:00" <br> "PRGM DATA WRITE, PGM1, COUNT, A(1. 2. 10), B(0. 0. 0)" <br> "PRGM DATA WRITE, PGM1, NAME, SAMPLE-1" <br> "PRGM DATA WRITE, PGM1, END, OFF" <br> "PRGM DATA WRITE, PGM1, EDIT END" <ul><li> When the program-related screen appears on the controller, the network settings are not valid. To edit from communication, switch to a screen other than for program editing. </li><li> When performing humidity-related editing on a temperature-only chamber, "NA:INVALID REQ" is returned. </li><li> When setting only the program name or counter without setting the temperature or humidity, "NA:DATA NOT READY" is returned. </li><li> When the timer is set for the specified number, "NA:CHB NOT READY" is returned. </li></ul> |

**_Note:_** Editing and/or programming via a direct communication with the GL controller is a delicate matter, which requires every command and action done sequentially and correctly. A command can only be repeated if it was initially entered incorrectly. A successful command already accepted by the GL controller cannot be reentered or an error "NA:INVALID REQ" will occur. If programming sequence is incomplete or a disruption of communication occurred, attempting to reprogram by repeating the program sequence will fail with "NA:INVALID REQ" message. One way to resolve this issue is to restart the GL Controller System and re-establish communication. If an error occurs one too many, the "EDIT CANCEL" command can be used to cancel and exit programming editing mode. This command simply ends the current editing and the GL controller exits the editing mode and is ready for the next command. **PGM1** refers to program stored in slot 1 or RAM:1. To create and store program in a desired location, include the location number of the program; e.g., PGM15.    

The following list outlines details of Program editing and Transmission data details.

1. The following two modes are available for program number editing.

    - New mode: Creates new program data. (Step data must be specified continuously from step 1.)
    - Overwrite mode: Enables editing of arbitrary step data for program data already created.

2. Use the following procedure to edit program data in new mode.

    - Set a create new start request.
    - Set the step data for step 1.
    - Set the step data for step 2, etc.,
    - Set the counter setting (can be omitted).
    - Set the file name (can be omitted).
    - Set the end condition (can be omitted).
    - Set a create new end request.

3. Use the following procedure to edit program data in overwrite mode. Set the overwrite start request.

    - Set the step data for the desired step.
    - Set the overwrite end request.

4. The following is the description method.

Table 3.9A Transmission Data details

| Setting    | Detailed Descriptions | Default value | 
|------------|--------------------|---------------|
| New mode Descriptions: New Start         | "EDIT START"       |              |     
| New mode Descriptions: New end           | "EDIT END"         |               |
| New mode Descriptions: New cancel        | "EDIT CANCEL"      |               |
| Overwrite Descriptions: Overwrite start  | "OVER WRITE START" |               |
| Overwrite Descriptions: Overwrite End    | "OVER WRITE END"   |               |
| Overwrite Descriptions: Overwrite cancel | "OVER WRITE CANCEL" |               |

Table 3.9B Transmission Data and Step Data Descriptions 

 The setting data is outlined and described in the following table. 

| Detailed Descriptions   | Default Value | 
|----------------------------------|-------|
|"STEPxx,setting-data" |         | 
| Temperature set point: "TEMPx.x to xxx.x "      | 23.0    | 
| Temperature gradient: "TRAMPON" or "TRAMPOFF"    | 0FF     | 
| Humidity set point: "HUMIx to xxx" ("HUMI OFF" to turn off) | |
| Humidity gradient: "HRAMPON" or "HRAMPOFF"       | OFF | 
| Time setpoint: "TIMEx:xx to xxxx:xx"              | 0:00   |
| Rate of change setpoint: "TRATE xxx"                 | - | 
| Soak time control setting: "GRANTY ON" or "GRANTY OFF"  | GRANT OFF | 
| Refrigerator (Freezing) setting: "REFxx" where xx is between 0 and 9   | 9 (auto) | 
| Time-signal setting: "RELAY ON x. x…." or "RELAY OFF x. x...."  | ALL OFF | 
| Pause: "PAUSE ON" or "PAUSE OFF"                 | OFF  | 
| Air Circulator airflow setpoint: "FANxx" with xx is "1" to "4"    | 4  | 
| Dehumidifier setpoint: "DEHUMIxx" xx is "0" and "2" or "9"  | 9  | 
| Auxiliary humidifier setpoint: "AUXHUMIxx" xx ius "0" to "8" , "9"  | 9  | 


**_Note:_** When a parameter is omitted, the value of the previous step is set; the previous step is set to the default values. A comma may be used to separate each command issued all together. Example: "TEMPxx, TRAMPOFF,TIME1:00". Regarding the time signal settings, if one or more time signal settings are enabled (ON), set the time signal enable setting "ON". If all time signal settings are disabled (OFF), set the time enable setting to "OFF". 


Table 3.9C Step Data Descriptions 

| Detail Setting | Detailed Descriptions | Omitted Parameter Value | 
|-------------|-------------------------|-----------|
| Counter setting | "COUNT, A(x. x. x)[ , COUNT, B(x. x. x)]" where A(x. x. x) = A(repeat start step number, repeat end step number, number of repeat cycles) <ul><li> Either COUNT, A or COUNT, B can be omitted. </li><li> To set both, separate with a comma (,). <br> Example: "COUNT, A(1. 2. 3), B(5. 7. 10)" </li></ul>   |   0.0.0 | 
| File name | "NAME,file-name" <ul><li> The file name can be up to 15 single-byte characters. </li><li> Lower case letters are converted to upper case letters. </li><li> The at symbol (@) cannot be used two or more times in succession in the file name. <br> "ABC@DEF": OK <br> "ABC@DE@": OK <br> "ABC@@DE": Not OK | PGM-xx | 
| Temp upper limit absolute alarm value | "HTEMP,xxxx" | Upper limit of the chamber's allowable range | 
| Temp lower limit absolute alarm value |"LTEMP,xxxx" | Lower limit of the chamber's allowable range | 
| Humi upper limit absolute alarm value |"HHUMI,xxxx" | Upper limit of the chamber's allowable range |
| Humi lower limit absolute alarm value |"LHUMI,xxxx" | Upper limit of the chamber's allowable range |
| Start condition setting |"PRE MODE, parameter 1, parameter 2", where parameter 1: "TEMP" and "HUMI" can be specified; parameter 2: "OFF", "SV", or "PV" can be specified. Example: <ul><li> "..., PRE MODE, TEMP, SV": Start condition temp setting value. </li></ul><ul><li> "..., PRE MODE, TEMP, PV": Start condition temp measurement value. </li></ul><ul><li>  "..., PRE MODE, HUMI, OFF": Start condition No humidity start condition. </li></ul>  |OFF | 
| Start temperature setting | "PRE TSV,xxx" Can be specified when specifying "temperature setting value" in start setting (if an error occurs, "NA: PARA ERR"). | 23 &deg;C | 
| Start humidity setting | "PRE HSV,xxx" Can be specified when specifying "humidity setting value" in start setting (if an error occurs, "NA: PARA ERR"). | 60 %RH | 
| Termination condition | "END,end-condition" <br> The end condition following current program completion can take on a number of actions: <ul><li> Start constant operation: "END, CONSTANT, Constant No.", where Constant No. 1, 2, 3 can be selected to start the constant mode. </li></ul><ul><li> Set GL controller in Standby mode: "END, STANDBY". </li></ul><ul><li> Start the next program (and step 1): "END, RUN, PTN#", where # is the program number provided by the operator; start the next program with specified step number: "END, RUN, PTN#, STEP#; Program number will be set by the GL Controller System based on the given number at the time of program creation. </li></ul><ul><li> *Note:* Constant No. 1, 2, 3 will be available when the constant No. option is enabled. Program number will be set by the GL Controller System based on the given number at the time of program creation. If the end condition is omitted, "END, OFF" will be set. "END, HOLD" is currently not supported. </li></ul>  | OFF | 

Refer to the section "APPLICATION: EXAMPLES" for details on the use of "PRE MODE" command features. 

**Deleting program file**

| Main command | Option parameter | Transmission data | Detailed Descriptions | 
|-------|--------|----------|--------------------------------|
| PRGM ERASE | RAM: program number | - | *Description* Deletes or edits the specified program data. <br> *Transmission data format:* - <br> *Setting command example:* "PRGM ERASE, RAM:1" <ul><li> This command deletes all steps of the specified program data. </li><li> When the program data-related screen appears on the controller, deletion of the network is not valid. (To delete from communication, switch to a screen other than for program editing.) </li><li> Returns "NA:DATA NOT READY" in the following cases. When there is no program data in the specified number. </li><li> Returns "NA:CHB NOT READY" in the following cases. <br> When the specified pattern is operating. <br> When the timer is set for the specified number. <br> When the specified pattern is registered to an end condition (next program).  | 


**Editing remote program data**

| Main command | Option command | Transmission data | Detailed Descriptions | 
|-------|--------|----------|--------------------------------|
| RUN PRGM     | -              | Program data | *Description:* Sets remote program operation. (Remote program operation starts when the setting is completed.) <br> *Transmission data format:* See Table 3.10. <br> *Setting command example:* "RUN PRGM, TEMP10.0 GOTEMP23.0 HUMI85 GOHUMI100 TIME1:00" <ul><li> When performing humidity-related editing on a temperature-only chamber, "NA:INVALID REQ" is returned. </li></ul>  | 

**_Procedure:_** Remote program data editing

1. Remote program operation is a one-step program operation that enables control of editing, starting, and ending from the host computer. 

2. The command contains a series of controls or settings (see above sample command); once issued, remote program operation commences.  

3. When program operation ends, the final settings are retained. **_Note:__* The end condition is not defined in the remote program data.

4. By setting an interrupt mask, the end of remote program operation can be recognized. 

5. See the "MASK" setting command or "SRQ?" monitor command. 

6. To change the operation state, use the "MODE" or "PRGM" setting command. For example, to change remote operation state to STANDBY, issue "MODE,STANDBY" or "MODE,OFF"; to change remote operation state to CONSTANT, issue "MODE,CONSTANT,1" to start CONSTANT 1; "MODE,CONSTANT,2" to start CONSTANT 2, etc. The "PRGM" setting command can also be used to start a new program from profile. 

| Setting | Format | Example| 
|---------|--------|--------|
| Start temperature setting | "TEMP" | "TEMP23.0"|
| Endpoint temperature setting (can be omitted) | "GOTEMP" | "GOTEMP30.0"  |
| Start humidity setting (can be omitted) | "HUMI" | "HUMI100" ("HUMI OFF" to turn off humidity control) |
| Endpoint humidity setting <br> (can be omitted) | "GOHUMI" | "GOHUMI50" |
| Time Setting | "TIME" | "TIME99:59"|
| Refrigeration capacity setting (can be omitted) | "REF" | "REF9" |
| Time-signal setting (can be omitted) | "RELAYON" or "RELAYOFF" | "RELAY,1,2" | 


**_Note:_** If the endpoint temperature (humidity) setting is omitted, the start temperature (humidity) setting is used. If the refrigeration capacity setting or time-signal setting is omitted, the setting for the previous remote program operation is used. (The default refrigeration capacity setting is "REF9", and the default time-signal setting is "OFF" for all.) The order for describing the settings cannot be changed. 


**Constant mode specimen temperature settings**

| Main command | Option command | Transmission data | Detailed Descriptions | 
|-------|--------|----------|--------------------------------|
| TEMP PTC | - | Specimen temperature status Maximum deviation Minimum deviation | *Description:* Sets the specimen temperature control set point in constant mode. <br>*Transmission data format:* "specimen-temperature-status, maximum-deviation, minimum-deviation" <br> *Setting command example:* "TEMP PTC, PTCON, DEVP10.0, DEVN-10.0" <ul><li> Specify the specimen temperature status as follows: <br> --Specimen temperature control enabled: "PTCON" <br> --Specimen temperature control disabled: "PTCOFF" </li><li> Specify the maximum deviation as follows: "DEVP-numerical-value" <br> --Specify the numerical value from 0.0 to 50.0. </li><li> Specify the minimum deviation as follows: "DEVN-numerical-value" <br> Specify the numerical value from -50.0 to 0.0. </li></ul> |


**Specimen temperature control parameter settings**

| Main command | Option command | Transmission data | Detailed Descriptions | 
|-------|--------|----------|--------------------------------|
| PTC | - | Upper limit, <br> Lower limit, <br> P parameter, <br> Filter value, <br> I parameter, <br> Option setting 1, <br> Option setting 2  | *Description:* Sets the specimen temperature control parameters. <br>*Transmission data format:* "upper-limit, lower-limit, P-parameter, filter-value, I-parameter, option-setting-1, option-setting-2" <br> *Setting command example:* "PTC, 150.0, -40.0, 1.0, 36.0, 2.0, 0.0, 0.0" <ul><li> Specify the upper limit from the chamber lower limit setting to the chamber upper limit setting. </li><li> Specify the lower limit from the chamber upper limit setting to the chamber lower limit setting.</li><li> Specify the P parameter from 0.0 to 100.0. </li><li> Specify the I parameter from 0.0 to 1000.0. </li><li> Specify the filter value from 0.0 to 1000.0. </li><li> Option setting 1 and option setting 2 are unused. Specify "0". </li></ul> |

Table 3.11 Reception State List 

| Main command | Option  |A  |B  |C |D |E |F |G |H |I |J |K |L |
|--------|------|--|--|--|--|--|--|--|--|--|--|--|--|
| POWER  | ON        |0  | 0 | 0|0 |0 |0 |0 |0 |0 |0 | 0|X |
|        | OFF       |Z  | 0 | 0|0 |0 |0 |0 |0 |0 |0 | 0|X |
| TEMP   | Sxxx      |0  | 0 | 0|0 |0 |0 |0 |0 |0 |0 | 0|X |
|        | Hxxx      |0  | 0 | 0|0 |0 |0 |0 |0 |0 |0 | 0|X |
|        | Lxxx      |0  | 0 | 0|0 |0 |0 |0 |0 |0 |0 | 0|X |
| HUMI   | Sxxx      |0  | 0 | 0|0 |0 |0 |0 |0 |0 |0 | 0|X |
|        | Hxxx      |0  | 0 | 0|0 |0 |0 |0 |0 |0 |0 | 0|X |
|        | Lxxx      |0  | 0 | 0|0 |0 |0 |0 |0 |0 |0 | 0|X |
| SET    |           |0  | 0 | 0|0 |0 |0 |0 |0 |0 |0 | 0|X |
| MODE   | OFF       |0  | 0 | 0|0 |0 |0 |0 |0 |0 |0 | 0|X |
|        | STANDBY   |0  | 0 | 0|0 |0 |0 |0 |0 |0 |0 | 0|X |
|        | CONSTANT  |0  | 0 | 0|0 |0 |0 |0 |0 |0 |0 | 0|X |
|        | RUNxxx    |0  | 0 | 0|0 |0 |0 |0 |0 |0 |0 | 0|X |
|RUN PRGM|           |0  | 0 | 0|0 |0 |0 |0 |0 |0 |0 | 0|X |
| PRGM   | RUN       |0  | 0 | 0|0 |0 |0 |0 |0 |0 |0 | 0|X |
|        | PAUSE     |x  | x | x|0 |x |x |0 |x |x |0 | 0|X |
|        | CONTINUE  |x  | x | x|x |0 |x |x |0 |x |0 | 0|X |
|        | ADVANCE   |x  | x | x|0 |0 |x |x |x |x |0 | 0|X |
|        | END HOLD  |x  | x | x|0 |0 |Z |0 |0 |Z |0 | 0|X |
|        | END OFF   |x  | x | x|0 |0 |0 |0 |0 |0 |0 | 0|X |
|        | END STBY  |x  | x | x|0 |0 |0 |0 |0 |0 |0 | 0|X |
|        | END CONST |x  | x | x|0 |0 |0 |0 |0 |0 |0 | 0|X |
| PRGM DATA WRITE|   |0  | 0 | 0|0 |0 |0 |0 |0 |0 |0 | 0|X |
| PRGM ERASE  |      |0  | 0 | 0|0 |0 |0 |0 |0 |0 |0 | 0|X |
| KEY PROTECT |      |x  | 0 | 0|0 |0 |0 |0 |0 |0 |0 | 0|X |
| MASK        |      |0  | 0 | 0|0 |0 |0 |0 |0 |0 |0 | 0|X |
| SRQ         |      |0  | 0 | 0|0 |0 |0 |0 |0 |0 |0 | 0|X |
| DATE        |      |0  | 0 | 0|x |x |x |0 |0 |0 |0 | 0|X |
| TIME        |      |0  | 0 | 0|x |x |x |0 |0 |0 |0 | 0|X |
| TIMER WRITE |      |0  | 0 | 0|0 |0 |0 |0 |0 |0 |0 | 0|X |
| TIMER ERASE |      |0  | 0 | 0|0 |0 |0 |0 |0 |0 |0 | 0|X |
| TIMER       |      |0  | 0 | 0|0 |0 |0 |0 |0 |0 |0 | 0|X |


The following table lists the keys (legends) for the preceding table. 

| Column Header   | Description        |
|----------|------------------------------|
| A        |  Instrumentation OFF state  |
| B        |  Operation stopped          |
| C        |  Constant operation state   |
| D        |  Program operation state    |
| E        |  Program operation paused   |
| F        |  Program operation end (hold, last setting kept) |
| G        |  Remote program operation   |
| H        |  Remote operation suspended (paused)     |
| I        |  Remote operation end (hold)   |
| J        |  When change of Setting   |
| K        |  When operation protection is:   |
| L        |  When remote protection is:  |


# 4 APPLICATION: EXAMPLES

This chapter explains several applications with the communication function by means of flowcharts. Examples and explanations have been generalized. Communication function can therefore be applied as permitted by your computer and the software it provides along with the available communication hardware. For a general non-proprietary software, the PuTTY open-source terminal emulator for SSH communication is used as an example. Troubleshooting and system protection have been left out in the explanations. The operator is inferred to take all or what necessary measures to deal with system errors.

**_Procedure:_** 

1. Set up communications between the chamber and computer before starting the program. 

2. Communication quality can be lost in certain physical environments.  It is recommended to add processing capabilities that re-send communications when settings are not updated or when an "OK : xxx" response is not returned. This can happen when commands are not correctly received, when keys are locked, or because of high or low limit alarms. 

3. Ensure safety in and around the chamber before starting operation. 

## 4.1 Monitor Chamber Control Status from Computer 

Chamber control status can be monitored from a chamber using the monitor commands (see Section 3.2). The following flowchart shows how to display target temperature and humidity, operating mode, and any alarms which have occurred. Together there are four separate commands to be issued in the input box; each command is issued at the communication terminal one at a time. 

![Mode monitor flowchart](https://espec.com/ewcimg/gl/figures/3997539316-mon-cmd-disagram-ex41a.PNG)

Using the open-source PuTTY terminal emulator, these four commands are issued (and their corresponding responses received) as follows: 

![Responses of chamber to four separate monitor commands](https://espec.com/ewcimg/gl/figures/2823703783-ch4ex1-expl-001.png)

## 4.2 Edit Test Setup from Computer 

The following flowchart shows how to set target temperature to 50°C, target humidity to 80%, and the constant mode. Refer to Section 3.3 for details on how to apply the setting commands. 

![Setting command flowchart](https://espec.com/ewcimg/gl/figures/2494246151-ex1-flowchart-001.PNG)

The following depicts the series of commands issued to the chamber from the host computer (running a software such as PuTTY). 

![Setting commands via PuTTY communication](https://espec.com/ewcimg/gl/figures/2754184839-mode-chk-001.png)

**_Note:_** The last command "MODE?" is not part of the flowchart; it was issued to confirm the operating status. It could be added to the flowchart above the End block as input box with: Send "MODE?" to chamber

## 4.3  Remote Programming

The following presents an example to create a program that specifies the initial condition(s) on temperature and/or humidity SP or PV. The program also contains a step (or statement) that executes a new program when the current program completes all its steps. As an example, the next program to be executed is program number 15. This program must exist before the current program is executed. This program example also illustrates the use of GL looping feature. 

To start programming from remote communication, it's a good idea to issue "PRGM USE?" command first to determine the next available program slot.

PRGM USE? 

In the response, the first number specifies the total number of programs, followed by program numbers, listed in sequence, separated by commas. This information allows us to determine the next program number to use. **_Note:_** If any program number in sequence is skipped or missing, that slot is available for creating (or storing) a new program. 

**_Procedure:_** 

1. Proceed to establish communication via TCP or Serial. 

2. Probe the number of program(s) and program slots already in use: 

    `PRGM USE?`

3. Determine and decide the program number to use for the new program.

4. Enter the following steps sequentially: 

    `PRGM DATA WRITE,PGM25,EDIT START` 

    `PRGM DATA WRITE,PGM25,PRE MODE, TEMP, SV`

    `PRGM DATA WRITE,PGM25,PRE TSV,25.5`

    `PRGM DATA WRITE,PGM25,STEP1,TEMP26.8,GOTEMP30.0,TIME1:00`

    `PRGM DATA WRITE,PGM25,STEP2,TEMP35,TRAMP OFF,GRANTY ON, REF0, TIME1:00`

    `PRGM DATA WRITE,PGM25,STEP3,TEMP35,GOTEMP45.0,TIME1:00`

    `PRGM DATA WRITE,PGM25,COUNT,A(2.3.4),B(0.0.0)`

    `PRGM DATA WRITE,PGM25,STEP4,TEMP45,GOTEMP OFF,GRANTY ON,TIME1:00`

    `PRGM DATA WRITE,PGM25,END,RUN,PTN15,STEP1`

    `PRGM DATA WRITE,PGM25,NAME,PROGNAME`, where "PROGNAME" is the name of the program being created. 

    `PRGM DATA WRITE,PGM25,EDIT END`

5. Reissue the "PRGM USE?" command to check if the program has been created successfully.

6. To execute the program remotely, issue: 

    `PRGM RUN,RAM:25,STEP1`

# 5 SPECIFICATIONS

## 5.1 GP-IB Specifications 

GP-IB communication protocol is currently unsupported. However, this section outlines the details of the GP-IB communication protocol for future operation when it becomes available. Cable and signal lines must conform to IEEE standard. 

Table 5.1 Pin Assignment

| Pin No.| Signal | Connection |
|-----|--------------|------------|
| 1   | DI01 | Connected | 
| 2   | DI02 | Connected |
| 3   | DI03 | Connected |
| 4   | DI04 | Connected |
| 5   | EO1  | Connected |
| 6   | DAV  | Connected |
| 7   | NRFD | Connected |
| 8   | NDAC | Connected | 
| 9   | IFC  | Connected |
| 10  | SRQ  | Connected |
| 11  | ATN  | Connected |
| 12  | Shield | Connected |
| 13  | DI05 | 	Connected |
| 14  | DI06 | 	Connected |
| 15  | DI07 | Connected |
| 16  | DI08 | 	Connected | 
| 17  | REN  | 	Connected | 
| 18  | DAV ground | Connected |
| 19  | NRFD ground | Connected | 
| 20  | NDAC ground | Connected | 
| 21  | IFC ground | Connected |
| 22  | SRQ ground | Connected |
| 23  | ATN ground | Connected |
| 24  | EO1 and REN ground | Connected |

**Address:** Address can be selected from 1 ~ 16 and changed from the instrumentation panel. It is not necessary to restart the system after changing the address.

 
**Interface Support**

| Function	| Level	| Remarks| 
|-------|-------|-------------------------|
| Source handshake	| SH1| Contains all source handshake capabilities. |
| Acceptor handshake |AH1 | Contains all acceptor handshake capabilities. |
| Talker	| T6	| Basic talker; Serial port; Does not have talk only MLA talker cancel. |
| Listener |	L4	| Basic listener; Does not have listen only MTA listener cancel. |
| Service request	| SR1	| Service request |
| Remote-Local	| RL2 |  Contains all remote-local functions except local lockout.  However, does not support GTL address command. | 
| Parallel poll	| PP0 | Does not have parallel poll. |
| Device clear	| DC1| Contains all device clear functions. |
| Device trigger | DT0 | Does not have device trigger. |
| Controller	| C0	| Does not have system controller; Does not have IFC send/controller-in-charge; Does not have REN send; Does not have SRQ response; Does not have interface message; Does not have control receive; Does not have control relinquish;  Does not have self control receive/relinquish;  Does not have parallel poll; Does not have control receive/relinquish in synch with handshake. |

**Control Bus Support** 

Table 5.3 Control Bus Support 

|Control Bus|	Support|	Remarks|
|-------|--------|------------------------|
|ATN    | Supported | Confirms to IEEE488 |
|IFC    | Supported | Confirms to IEEE488 |
|REN    | Supported | Confirms to IEEE488 |
|SRQ    | Supported | Confirms to IEEE488 <br> **_Note:_** Supports serial poll but not parallel poll. |
|EO1    | Supported | Confirms to IEEE488 | 


**Universal Command Support**

Table 5.4 Universal Command Support

|Command|	Support|	Remarks|
|-------|--------|------------------------|
|LLO    | Not Supported | To make communication control unconditional when communications are enabled. |
|DCL    | Supported     | Operates the same as in IFC reception. |
|PPU    | Not Supported | Does not have a parallel poll, so PPU support is unnecessary. |
|SPE    | Supported     | Support SRQ, therefore SPE support is necessary. |
|SPD    | Supported     | Support SRQ, therefore SPD support is necessary. |

**Address Command Support**

Table 5.5 Address Command Support

|Command|	Support|	Remarks|
|-------|--------|------------------------|
|GTL    | Not Supported	|
|SDC    | Supported     | Confirms to IEEE-488. |
|PPC    | Not Supported | Does not have a parallel poll, so PPC support is unnecessary.|
|GET    | Not Supported | To make communication control unconditional when communications are enabled. |
|TCT    | Not Supported | Does not have controller capabilities.|


Figure 5.1 Serial Poll Register 

![Serial Poll Register](https://espec.com/ewcimg/gl/figures/319586361-tab5_1-serial-poll-register.png)


## 5.2 RS-232C Specifications

### 5.2.1 Cable

The serial cable for data transmission and communication must meet the specified requirement of the EIA RS-232C Standard, an equivalent to the Japanese Industrial Standard or RS-232C JIS C-6361. 

The EWC V4 hardware that hosts the GL Controller System has a daughterboard with a serial connector. For RS-232C communication, a straight-through DB9 cable connects the daughterboard’s serial connector to a separately powered RS-232C communication board. The RS-232C board connects to a USB-to-RS-232 adapter, which plugs into a USB port on the PC running the communication software.

### 5.2.2 Signal Lines
To ensure the correct pin connection, examine the pin assignment in the following table. 

Table 5.6 RS-232C Pin Assignment 

|Pin No.|	Signal (JIS)|	Signal|	Connection|
|-----|---------|-------------|-------------|
|1 | FG	| Protective ground or cable shield	| Not Connected |
|2 | SD	| Transmission data	| Connected |
|3 | RD	| Reception data	| Connected |
|4 | DR	| Data set ready	| Connected |
|5 | SG	| Signal line ground |	Connected |
|6 | ER	| Data terminal ready |	Connected |
|7 | CS	| Transmission enabled |	Connected |
|8 | RS	| Send request | Connected |

### 5.2.3 RS-232C Communication Process and Characteristics

The RS-232C communication system is based on an asynchronous, unipolar (or bipolar), full-duplex, serial communication standard. The communication system is setup with data sent in packets with bits framed together to form a complete message. To synchronize data framing, it applies start bits, data bits, parity bits (for error checking) and stop bits to end the message. Its full-duplex feature utilizes separate Tx and Rx lines to allow simultaneous communication. 

The following table outlines the characteristics of the RS-232C communication process. 

| Type | Description | 
|------|-------------------------|
| Communication System | Modulated full-duplexing | 
| Transmission Rate | Selectable from 4800, 9600 and 19200 bps (see figure below).  Can be selected from the instrumentation panel.  It is not necessary to restart the system after changing the transmission rate. | 
| Data Bit| 	Data length: 8 <br> Stop bits: 1 <br> Parity check: OFF <br> The above setting cannot be changed by users. | 
| Flow Control | Xon/Xoff control: OFF <br> Si/So control: OFF <br> The above setting cannot be changed by users. |
| Local Echo| Not supported | 

The following figure depicts the RS-232C configuration provided by the GL Controller System. 

![RS-232C Communication Setup](https://espec.com/ewcimg/gl/figures/S2_1_3-rs232-interface-001.png)

## 5.3 RS-485 Specifications 

Table 5.7 RS-485 Pin Assignment 

|Pin No.|	Signal (JIS)   |Signal	| Connection| 
|-----|---------|-------------|-------------|
|1|	SD+	|Send Data +| Connected|
|2|	SD-	|Send Data -| Connected|
|3|	RD+	|Receive Data +| Connected|
|4|	RD-	|Receive Data -| Connected|
|5|	GND	|Signal Ground | Connected|
|6|	GND	|Signal Ground | Connected| 

The following table outlines the characteristics of the RS-485 communication process.  

| Type | Description | 
|----------|------------------------------|
| Communication System	| Bi-directional full duplex. |
| Transmission Rate	| Selectable from 4800, 9600 and 19200 bps. Can be selected from the instrumentation panel.  It is not necessary to restart the system after changing the transmission rate. |
| Maximum Transmission Distance | 500M |
| Maximum Number of Chambers Connectable | 16 |

# 6 COMMUNICATIONS SOFTWARE 

There are several choices available for communications software. 

## 6.1 Open-Source SSH Terminal Emulator  

For remote communication via Ethernet TCP/IP protocol, an SSH and Telnet terminal emulator, called PuTTY, can be used. It is a free implementation of SSH and Telnet for MS Windows and GNU/Linux or UNIX platforms, which can be downloaded at this web site: 

https://www.chiark.greenend.org.uk/~sgtatham/putty/ 

Please refer to the legal warning posted on the web site.

Refer to Section 2.1.5 for a step-by-step procedure to set up PuTTY on your MS Windows-based PC. 

For remote communication via serial interface (e.g., RS-232C), *Termite* RS232 terminal (by CompuPhase) can be used to communicate and control the GL controller. It is a free software for personal and commercial use.

https://www.compuphase.com/software_termite.htm 

The following figure depicts a typical serial configuration to connect to the GL controller for remote control and operation. 

![Termite RS-232C serial configuration ](https://espec.com/ewcimg/gl/figures/3075966709-termite-comm-001.png)


## 6.2 ESPEC Support Page  

Users who need to program their own solution may look into LabVIEW drivers using an RS-232C interface. For more information, visit ESPCE support web page at:

https://espec.com/na/products/controllers/gl_controller

Additionally, independent programming solutions to control the GL controller are available via the application of ChamberConnectLibrary using Python 3. The library is available as an AS-IS software at GitHub. The user simply downloads or clones the library from GitHub (available to the public), build or create Python 3 environment to use the library.