This page contains all information regarding the Graphics Device abstraction API.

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
|`supported_mssa_levels`|`std::vector<UINT8>`|Array containing all the MSAA sample counts that the device supports|

## Private Member Data
|Name|Type|Description|
|----|----|-----------|
|`m_minimum_feature_level`|`D3D_FEATURE_LEVEL`|Direct3D feature level that the system will use, by this default feature level 11.0 is used|
|`m_dxgi_factory`|`WRL::ComPtr<IDXGIFactory2>`|Direct3D feature level that the system will use, by this default feature level 11.0 is used|
|`m_device`|`WRL::ComPtr <ID3D12Device>`|Direct3D feature level that the system will use, by this default feature level 11.0 is used|
|`descriptorSizes`|`DescriptorSizes `|Direct3D feature level that the system will use, by this default feature level 11.0 is used|
|`m_graphics_command_queue`|`CommandQueue*`|Direct3D feature level that the system will use, by this default feature level 11.0 is used|

## Public Methods

## Private Methods