5: TryHackMe Exercise OSINT Investigation – Missing Person Challenge
- Name: ANNIS NAZIRA BINTI ZAINAN (52215125325)
- Class: L01-B01
- Room: Missing Person Challenge

## 1. Overview
This challenge documents an Open-Source Intelligence (OSINT) investigation based on a missing-person scenario.
The objective was to use publicly available information, photographs, metadata, event details, and social media to identify 
possible locations and establish a timeline.

## Scenario:
<img width="1474" height="121" alt="Screenshot 2026-12-05 193856" src="https://github.com/user-attachments/assets/b8543553-c2c3-4330-8342-b1c8c8c1db05" />

## Methodologies Used
-Visual and Reverse Image Search
-EXIF Metadata Extraction
-Event and Geolocation Pivoting
-Social Media OSINT
-Business and Location Research

## 2. Reverse Image Search – MotoGP Photograph
The first image provided was MotoGP.jpg. I uploaded the photograph to Google Images and performed a reverse image search.
Reverse image search compares visual features of an image against indexed images and webpages. It can help identify landmarks,
buildings, events, and locations even when the original image does not contain an address.
<img width="1168" height="483" alt="Screenshot 2026-12-05 194315" src="https://github.com/user-attachments/assets/c923ce0a-817a-45e8-b449-e0129d66e6d5" />
<img width="1185" height="142" alt="Screenshot 2026-12-05 194437" src="https://github.com/user-attachments/assets/42d4aebe-f2bb-4819-b911-dcbe5e544873" />
The search results identified the circuit as:
## Pertamina Mandalika International Street Circuit

## 3. EXIF Metadata Extraction – MotoGP Image
<img width="1165" height="301" alt="Screenshot 2026-12-05 194337" src="https://github.com/user-attachments/assets/0b79f135-9f23-42c4-959d-6371bea35ef6" />
ExifTool is used to examine metadata embedded in image files.
The metadata extracted from the photograph showed:
-Date Taken: 5 October 2025
-Time Taken: 12:33:12
-Image Format: JPEG
The timestamp provided a useful clue about when the photograph was captured.

The timestamp provided a useful clue about when the photograph was captured.
<img width="1096" height="616" alt="Screenshot 2026-12-05 194400" src="https://github.com/user-attachments/assets/00f80029-42a5-4078-9b8b-c982561a936a" />
<img width="1186" height="127" alt="Screenshot 2026-12-05 195021" src="https://github.com/user-attachments/assets/51082b2f-37c6-4caf-bb3c-f7a0c5068c65" />

The calendar shown in the report listed the Indonesian Grand Prix at Mandalika from 3 October to 5 October 2025.
The recorded image date therefore aligned with the MotoGP event weekend.

## 4. Reverse Image Search – Food Photograph
<img width="808" height="583" alt="Screenshot 2026-12-05 195136" src="https://github.com/user-attachments/assets/a6c928e7-78c4-4979-bede-2efec712eb0f" />
<img width="1176" height="112" alt="Screenshot 2026-12-05 195224" src="https://github.com/user-attachments/assets/3c57f78d-9860-4ea4-ae86-27d96af30f3e" />

The next photograph was food.jpg.
I uploaded the image to Google Images and performed a reverse image search.
The results identified the restaurant as:
# Cantina Mexicana
The restaurant was identified in Kuta, Lombok, Indonesia.

## 5. EXIF Metadata Extraction – Food Photograph
<img width="1152" height="294" alt="Screenshot 2026-12-05 195350" src="https://github.com/user-attachments/assets/861d281b-bb25-43ba-bc09-853c91aa3d15" />
<img width="1177" height="138" alt="Screenshot 2026-12-05 195448" src="https://github.com/user-attachments/assets/545586e6-6df7-4e14-ac5a-69f9c95ecf9b" />
I used ExifTool again to inspect the metadata of food.jpg.
The extracted timestamp was:
-Date Taken: 5 October 2025
Time Taken: 19:55:30
-Image Format: JPEG

The food photograph was recorded later on the same date as the MotoGP photograph.
This created a possible chronological connection between the two photographs.

The timestamps suggest that both images were captured on the same day, but they do not independently prove that the same person
took them or that the person travelled directly between the locations.

## 6. Searching for a MotoGP Afterparty
<img width="1173" height="502" alt="Screenshot 2026-12-05 195825" src="https://github.com/user-attachments/assets/cc5c9d9b-5d59-4ff1-9d5e-8ef7d7b4477b" />
<img width="1165" height="121" alt="Screenshot 2026-12-05 195845" src="https://github.com/user-attachments/assets/e3f8eaf8-79ed-48a0-8587-93a710924789" />

I searched Google using terms related to the MotoGP event and an afterparty in Indonesia.
The search led to a Facebook promotional post from Surfers Bar advertising an event associated with the MotoGP race on Sunday, 
5 October 2025. I then searched for the bar to identify its publicly listed address.
The business information in the report identified Surfers Bar in Kuta, Lombok, Indonesia.

## 7. Social Media OSINT – DJ Identification
<img width="1179" height="123" alt="Screenshot 2026-12-05 200056" src="https://github.com/user-attachments/assets/6842ee7b-77ba-488c-8423-b730c3777247" />
<img width="1011" height="595" alt="Screenshot 2026-12-05 200034" src="https://github.com/user-attachments/assets/8e9e85b3-2c2e-4b21-9751-c95dc1459a11" />

The Facebook promotional post from Surfers Bar revealed information about the DJ lineup.
The DJ identified in the supplied screenshot was:
# Bong Leleh
This provided another public-source lead associated with the event.

## 8. Geographical Pivot – Searching for Caves
<img width="1249" height="114" alt="Screenshot 2026-12-05 200318" src="https://github.com/user-attachments/assets/49b629b2-113f-4733-ad9f-803ac557f885" />
<img width="1027" height="574" alt="Screenshot 2026-12-05 200344" src="https://github.com/user-attachments/assets/95324965-75d9-492c-b9c7-12cf5fcfaa05" />
 I searched for caves around the area of Surfers Bar.This is an example of geographical pivoting. Geographical pivoting 
 involves using an identified location as a reference point to investigate other nearby landmarks, attractions, or businesses.
The search results shown in the report included:
-Gua Sumur Lombok
-Monkey Cave Lombok
-Goa Bunur Batu

The investigation then focused on Gua Sumur Lombok as a possible lead.

## 9. Correlating Gua Sumur Lombok and the DJ
<img width="1173" height="127" alt="Screenshot 2026-12-05 200550" src="https://github.com/user-attachments/assets/85457ce5-645e-4b6f-806f-2d414049dfc2" />
<img width="1164" height="394" alt="Screenshot 2026-12-05 200614" src="https://github.com/user-attachments/assets/2e5011ce-2b23-4efa-8c88-bd9b608288c7" />
<img width="1162" height="640" alt="Screenshot 2026-12-05 200637" src="https://github.com/user-attachments/assets/3ea73b9c-e9dd-4e6c-b82c-fae64e1fba5a" />
I searched Google for:
## Gua Sumur Bong Leleh
The results included a Facebook page for Gua Sumur Lombok.
The report used the page's publicly visible information as another investigative lead.
The page displayed location and contact information.


##  Methodology Summary

## Reverse Image Search
Google Images was used to identify possible locations from the MotoGP and food photographs.

## EXIF Metadata Analysis
ExifTool was used to inspect image timestamps and establish a possible timeline.

## Event Correlation
The extracted date was compared with the MotoGP calendar to identify the event period.

## Social Media Research
Public Facebook promotional material was used to identify an afterparty lead and the DJ lineup.

## Geographical Pivoting
Searches around the identified bar and for cave-related terms identified Gua Sumur Lombok as another location for investigation.

## Key Findings

-The MotoGP photograph was identified as being associated with Pertamina Mandalika International Street Circuit.
-The image metadata recorded a date of 5 October 2025, matching the Indonesian GP event weekend.
-Reverse image search identified the food photograph as associated with Cantina Mexicana in Kuta, Lombok.
-The food photograph metadata showed a later timestamp on the same date.
-A public Surfers Bar promotion advertised an event associated with the MotoGP race.
-The promotional material identified Bong Leleh in the DJ lineup.
-Geographical and keyword searches led to Gua Sumur Lombok as another investigative lead.

## Limitations

-Reverse image search results may be inaccurate.
-EXIF metadata can be altered or removed.
-Device timezone settings may affect timestamps.
-The report does not establish that the same person captured all photographs.
-Event promotions do not prove attendance.
-Search-result associations do not establish personal relationships.
-The investigation does not confirm a person's actual or current whereabouts.
