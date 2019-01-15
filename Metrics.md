|Net|MIoU|AR|AR small|AR medium|AR large|
|---|----|--|--------|---------|--------|
|UNet3|0.8445|0.513|0.229|0.689|0.718|
|UNet3+ASPP|0.8487|0.505|0.229|0.676|0.668|
|DNet|0.8324|0.491|0.222|0.661|0.556|
|RNet|0.8283|0.479|0.197|0.652|0.694|

### Legend

|Abbreviation|Explanation|
|-|-|
|MIoU|Mean Intersection over Union|
|AR|Average Recall at IoU over 0.5|
|AR small| AR for 0 < segment size < 32^2|
|AR medium| AR for 32^2 < segment size < 96^2|
|AR large| AR for 96^2 < segment size < ...|