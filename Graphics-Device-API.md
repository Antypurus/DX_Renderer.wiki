This page contains all information regarding the Graphics Device abstraction API.

This interface creates an abstraction layer around a Direct3D device and the data associated with it, on a fundamental level it stores and has methods for interfacing with the device. However, it also keeps data directly associated with it such as command queues and descriptors sizes, the decision to include this kind of data was made on the basis of the fact that these structures are unique to the GPU/device that created them and as such there is an underlying thigh coupling between these components.

Namespace:`DXR`

Header:`Core/Components/GraphicsDevice.hpp`

## Structures
### DescriptorSizes

```cpp
struct DescriptorSizes
{
	UINT64 RTV;
	UINT64 CBV_SRV_UAV;
	UINT64 DSV;
	UINT64 Sampler;
};

```
|Name|Type|Description|
|----|----|-----------|
|`RTV`|`UINT64 `|Size in bytes of a Render Target View Descriptor|
|`CBV_SRV_UAV`|`UINT64 `|Size in bytes of a Constant Buffer View Descriptor, Shader Resource View Descriptor or Unordered Access View Descriptor|
|`DSV`|`UINT64 `|Size in bytes of a Depth Stencil View Descriptor|
|`Sampler`|`UINT64 `|Size in bytes of a Sampler Descriptor|


## Public Member Data
|Name|Type|Description|
|----|----|-----------|
|`supported_mssa_levels`|`vector<UINT8>`|Array containing all the MSAA sample counts that the device supports|

## Private Member Data
|Name|Type|Description|
|----|----|-----------|
|`m_minimum_feature_level`|`D3D_FEATURE_LEVEL`|Direct3D feature level that the system will use, by this default feature level 11.0 is used|
|`m_dxgi_factory`|`ComPtr<IDXGIFactory2>`|Smart COM Interface Pointer to a DXGI Factory|
|`m_device`|`ComPtr<ID3D12Device>`|Smart COM Interface Pointer to a Direct3D 12 Device, this device is the one that all methods will operate on|
|`descriptorSizes`|`DescriptorSizes `|Structure containing the sizes in bytes of the descriptors of the GPU in usage|
|`m_graphics_command_queue`|`CommandQueue*`|Owning pointer to a command queue, this particular command queue is the one associated with graphics operations|

## Public Methods

### Default Constructor
#### Prototype
```cpp
GraphicsDevice()
```
#### Description
Default constructor for the Graphics Device, GPU is auto-selected by the framework. Currently, GPU auto-selection relies on picking the GPU Windows has assigned as default, this is usually the GPU that handles the rendering of the desktop.
#### Usage
```cpp
...
DXR::GraphicsDevice device;
...
```

### GPU Selection Non-default constructor
#### Prototype
```cpp
GraphicsDevice(UINT8 DeviceIndex);
```
#### Description
Constructor for the Graphics Device, the GPU used in this device is selected by its index.
#### Parameters
|Parameter Name|Type|Description|
|--------------|----|-----------|
|`DeviceIndex`|`UINT8`|Controls the index of the GPU the device is created with, 0 is the default system GPU, anything else will depend on the system hardware configuration|
#### Usage
```cpp
...
DXR::GraphicsDevice device(1);
...
```

### operator->
#### Prototype
```cpp
ID3D12Device* operator->() const
```
#### Description
Allows us to interface directly with the Direct3D device COM interface API through the usage of the drill-down behavior present in operator->.
#### Return Value
 - Type:`ID3D12Device*`
 - Description: returns the Direct3D Device COM interface associated with the device instance.
#### Usage
```cpp
...
DXR::GraphicsDevice device;
device->GetNodeCount();
...
```

### GetDXGIFactory
#### Prototype
```cpp
IDXGIFactory2* GetDXGIFactory() const
```
#### Description
Getter for the DXGI factory the device has created
#### Return Value
 - Type:`IDXGIFactory2*`
 - Description:DXGI Factory the device has created
#### Usage
```cpp
...
DXR::GraphicsDevice device;
IDXGIFactory2* factory = device.GetDXGIFactory();
...
```

### GetDescriptorSizes
#### Prototype
```cpp
DescriptorSizes GetDescriptorSizes()const;
```
#### Description
Fetches the sizes in bytes of the descriptors for the GPU in usage
#### Return Value
 - Type:`DescriptorSizes`
 - Description: Struct containing the size in bytes of the various descriptors
#### Usage
```cpp
...
DXR::GraphicsDevice device;
DXR::DescriptorSizes sizes = device.GetDescriptorSizes();
UINT64 RTV_descriptor_size = sizes.RTV;
...
```

### CheckSupportedMSAALevels
#### Prototype
```cpp
void CheckSupportedMSAALevels(DXGI_FORMAT backbufferFormat);
```
#### Description
Checks the GPU MSAA sample count support for a given backbuffer format. Results are acessible through the public vector containing supported MSAA sample counts.
#### Parameters
|Parameter Name|Type|Description|
|--------------|----|-----------|
|`backbufferFormat`|`DXGI_FORMAT`|Backbuffer format against whom MSAA sample count support is checked against|
#### Usage
```cpp
...
device.CheckSupportedMSAALevels(DXGI_FORMAT_R8G8B8A8_UNORM);
std::vector<UINT8> supported_quality_levels = device.supported_mssa_levels;
...
```

## Private Methods