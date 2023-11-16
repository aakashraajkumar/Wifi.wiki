# Capture various Wi-Fi traffic as per the below instruction.

## a.capture open wifi -personal.

## b.Wi-Fi with WPA2 –Personal (As an insider)

### probe request

![ip probe request](https://github.com/aakashraajkumar/Wifi/assets/73184652/db288dfe-4238-4b85-ae76-50f540b7f976)

### probe response
![probe response](https://github.com/aakashraajkumar/Wifi/assets/73184652/787d88dc-09b1-4114-86ab-66225d11f4d5)

### Authentication Request
![authentication request](https://github.com/aakashraajkumar/Wifi/assets/73184652/05e850fa-da21-4659-950c-ec808b0e329d)

### Authentication response
![authentication response](https://github.com/aakashraajkumar/Wifi/assets/73184652/36824360-34eb-4e05-b3f2-62f12523035a)

### Association request
![association request](https://github.com/aakashraajkumar/Wifi/assets/73184652/6adcb876-b3ca-4395-9dfc-0a82ebe399da)

### Association response
![associaation response](https://github.com/aakashraajkumar/Wifi/assets/73184652/30c4b6a0-a5d3-4609-a29a-c9cc455d880f)


b.Capture the 4-way handshake of wpa2 and analyze the various keys transmitted during the process.

The below screenshot will give the information of 4 way handshake which has EAPOL protocol.
![4-way handshake](https://github.com/aakashraajkumar/Wifi/assets/73184652/330d679f-18c5-4d83-8ba9-311e31f334bc)

# Wi-Fi with WPA2 – Personal (As an outsider)
c. After capturing the traffic as an outsider, with the available information, try to identify the Wi-Fi header details.

### Beacon frame
![beacon frame](https://github.com/aakashraajkumar/Wifi/assets/73184652/f5870965-0589-48d3-a4b5-0d01159c7704)

### probe request 
![probe request](https://github.com/aakashraajkumar/Wifi/assets/73184652/2ef0f8fc-66a9-48f7-9f13-87dc3e34d5dc)

### probe response
![probe response](https://github.com/aakashraajkumar/Wifi/assets/73184652/5d34d9a2-4f39-4fba-b704-6edde51b2ae3)

### Acknowledgement
![authentication 2](https://github.com/aakashraajkumar/Wifi/assets/73184652/1d7025c5-95f5-4a12-a119-e8acb06f9afa)

### d.wifi with WPA3 - personal
d. Analyse the difference between key exchanges in wpa2 and wpa3.

Comparing with the WPA2 PCAP file, we could observe that instead of Beacon Frame, Probe Request, and Probe Response, in WPA3 there are Clear-to-Send, Request-to-Send, Acknowledgement, and Data involved in the 802.11 packets.

### e. Wi-Fi with WPA2 – Enterprise
a.Analyse the Wi-Fi header parameters for each of the traffic files captured.

### Beacon Frame
![enterprise wpa3](https://github.com/aakashraajkumar/Wifi/assets/73184652/a3d03e1f-8542-4dd0-b859-6da46cc396df)

### Probe response
![probe response wpa3](https://github.com/aakashraajkumar/Wifi/assets/73184652/27ab0bb0-a4a0-4764-8692-7f611c9b69f3)

### Acknowledgement
![acknowledgement](https://github.com/aakashraajkumar/Wifi/assets/73184652/d727a6b1-3a58-43b0-860a-9622a56a309c)

### Authentication
![authentication wpa3](https://github.com/aakashraajkumar/Wifi/assets/73184652/9747e0cf-9209-4da0-abd7-4423c10d28da)

### Request identity
![request identiry](https://github.com/aakashraajkumar/Wifi/assets/73184652/69ef2cf3-947d-4639-8d0b-5dc58a127878)

### Response identity
![response identity wpa3](https://github.com/aakashraajkumar/Wifi/assets/73184652/06533ef1-e74f-4fef-8003-883b8e30ade8)

### 4-way handshake 
![4way handshake wpa3](https://github.com/aakashraajkumar/Wifi/assets/73184652/3adeb1bc-5529-4f64-8d2a-5915cf728014)

f. Mark your observations on the difference between wpa2 personal and wpa2 enterprise on the protocol level using the traffic captured.

The main difference between WPA2-Personal and WPA2-Enterprise is the credentials that are used.

### WPA2-Personal
![f1](https://github.com/aakashraajkumar/Wifi/assets/73184652/8ccdb22f-c575-4b00-bcec-58b20d5991fb)

### WPA2-Enterprise
![f2](https://github.com/aakashraajkumar/Wifi/assets/73184652/4433eeb3-43e0-4ac6-9702-b9b452852301)

## Perform wardriving using Wigile (Mobile application) and record your observations on various technical and sensitive details related to Wi-Fi which are available public.
2q22q2  
![ggogle earth](https://github.com/aakashraajkumar/Wifi/assets/73184652/56698fb5-a4ef-48b3-9c4f-0b7dea6a20c0)


We are able to see the latitude and longitude location of the Access Point.

We are also able to see the Channel in which the Access Point is broadcasting the beacons.

We are able to see the AuthMode and MAC address of the Access Point.

The KML file was imported to Google Earth and the location of the different access points were seen in the map.








