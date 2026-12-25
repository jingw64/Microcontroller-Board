# BOM

I'm pretty sure KiCad can make a list of all the components you need for you based on footprints and stuff (?), but I'm going to list all the ones that I'll be using here just in case.

I'll also be including justifications for the components where necessary, since I think it's a good way for me to exercise judgment and learn to pick and choose components for my specific needs.

## Chips

| Component | Price | Justification | Image |
| ----------- | ----------- | ----------- | ----------- |
| [STM32F401CE](https://www.digikey.com/en/products/detail/stmicroelectronics/STM32F401CEU6/5051334) | $7.43 | Because it's from the general purpose family of STM32 chips, I figured it'd be a good chip to get familiar with. Additionally, I'm still trying to think of what specific things I want the board to be able to do, so I think this might be a good catch-all option to use while I'm still brainstorming. | ![An STM32F401CEU6 chip](https://ias-main-bucket-production.ams3.digitaloceanspaces.com/public/chips/stm32f401ce-6.jpeg) |
| [USBLC6-2SC6](https://www.digikey.com/en/products/detail/umw/USBLC6-2SC6/16705896) | $0.61 | As per the AN4879 STMicroelectronics hardware guideline, it is generally recommended to place ESD protection near USB receptacles if they're interfacing with a chip. I'm going with the USBLC6-2SC6 because it's specifically designed for protecting high speed interfaces, which USB 2.0 (what I'm using) falls under. | ![USBLC6-2SC6, an ESD protection chip](https://mm.digikey.com/Volume0/opasdata/d220001/medias/images/3028/MFG_USBLC6-2SC6.jpg) |

## SMDs

| Component | Price | Justification | Image |
| ----------- | ----------- | ----------- | ----------- |
| | | | |
| | | | |

## Components whose categories I don't know the name of

| Component | Price | Justification | Image |
| ----------- | ----------- | ----------- | ----------- |
| | | | |
| | | | |
