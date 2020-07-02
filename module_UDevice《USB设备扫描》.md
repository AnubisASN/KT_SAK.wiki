### 初始化： init(context: Context,handler: Handler)

### 读取当前usb设备的数量：deviceCount: Int

### 获取usb上所有的存储设备：usbMassAllDevice: Array<UsbMassStorageDevice>

### 检查usb设备的权限：checkPerssion(device: UsbMassStorageDevice): Boolean

### 根据position获取usb设备：getUsbMassDevice(position: Int): UsbMassStorageDevice?

### 根据设备获取路径：readDevice(device: UsbMassStorageDevice): FileSystem?

### 获取U盘的文件和文件夹：getUsbFiles(fileSystem: FileSystem): List<UsbFile>
