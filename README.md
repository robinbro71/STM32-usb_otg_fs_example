the driver im using is in the stm2cubemx in middleware and software pack in usb device as Communication device class (Virtual Comp port).
the function is in usbc_cdc_if.c. it's in CDC_Transmit_FS() and CDC_Receive_FS
i put the necessary code in CDC_Control_FS() and USBD_CDC_LineCodingTypeDef to enable the commoniication
