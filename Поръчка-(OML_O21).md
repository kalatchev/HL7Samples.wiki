
## Структура на OML_O21 съобщението

ЛИС iLab обработва само полетата с **чер (bold)**.

|SEQ|OPT|RPT / #|GROUP|NAME|
|---|---|---|---|---|
| 1 | R | 1 |  | **MSH** Message Header |
| 2 | O | * |  | SFT Software Segment |
| 3 | O | * |  | **NTE** Notes and Comments |
|  | O | 1 | Y | -- PATIENT |
| 4 | R | 1 |  | **PID** Patient Identification |
| 5 | O | 1 |  | PD1 Patient Additional Demographic |
| 6 | O | * |  | NTE Notes and Comments |
| 7 | O | * |  | NK1 Next of Kin / Associated Parties |
|  | O | 1 | Y | -- PATIENT VISIT |
| 8 | R | 1 |  | **PV1** Patient Visit |
| 9 | O | 1 |  | PV2 Patient Visit - Additional Information |
|  | O | * | Y | -- INSURANCE |
| 10 | R | 1 |  | IN1 Insurance |
| 11 | O | 1 |  | IN2 Insurance Additional Information |
| 12 | O | 1 |  | IN3 Insurance Additional Information, Certification |
| 13 | O | 1 |  | GT1 Guarantor |
| 14 | O | * |  | AL1 Patient Allergy Information |
|  | R | * | Y | -- ORDER |
| 15 | R | 1 |  | **ORC** Common Order |
|  | O | * | Y | -- TIIMING |
| 16 | R | 1 |  | **TQ1** Timing/Quantity |
| 17 | O | * |  | TQ2 Timing/Quantity Relationship |
|  | O | 1 | Y | -- OBSERVATION REQUEST |
| 18 | R | 1 |  | **OBR** Observation Request |
| 19 | O | 1 |  | TCD Test Code Detail |
| 20 | O | * |  | NTE Notes and Comments |
| 21 | O | 1 |  | CTD Contact Data |
| 22 | O | * |  | DG1 Diagnosis |
|  | O | * | Y | -- OBSERVATION |
| 23 | R | 1 |  | OBX Observation/Result |
| 24 | O | 1 |  | TCD Test Code Detail |
| 25 | O | * |  | NTE Notes and Comments |
|  | O | * | Y | -- SPECIMEN |
| 26 | R | 1 |  | **SPM** Specimen |
| 27 | O | * |  | OBX Observation/Result |
|  | O | * | Y | -- CONTAINER |
| 28 | R | 1 |  | SAC Specimen Container detail |
| 29 | O | * |  | OBX Observation/Result |
|  | O | * | Y | -- PRIOR RESULT |
|  | O | 1 | Y | -- PATIENT PRIOR |
| 30 | R | 1 |  | PID Patient Identification |
| 31 | O | 1 |  | PD1 Patient Additional Demographic |
|  | O | 1 | Y | -- PATIENT VISIT PRIOR |
| 32 | R | 1 |  | PV1 Patient Visit |
| 33 | O | 1 |  | PV2 Patient Visit - Additional Information |
| 34 | O | * |  | AL1 Patient Allergy Information |
|  | R | * | Y | -- ORDER PRIOR |
| 35 | O | 1 |  | ORC Common Order |
| 36 | R | 1 |  | OBR Observation Request |
| 37 | O | * |  | NTE Notes and Comments |
|  | O | * | Y | -- TIMING PRIOR |
| 38 | R | 1 |  | TQ1 Timing/Quantity |
| 39 | O | * |  | TQ2 Timing/Quantity Relationship |
|  | R | * | Y | -- OBSERVATION PRIOR |
| 40 | R | 1 |  | OBX Observation/Result |
| 41 | O | * |  | NTE Notes and Comments |
| 42 | O | * |  | FT1 Financial Transaction |
| 43 | O | * |  | CTI Clinical Trial Identification |
| 44 | O | 1 |  | BLG Billing |

Пример

```
MSH|^~\&|MultiLab||||201709180212||OML^O21|413448|P|2.5||||||||
PID|1||9706166900^^^GRAO^NI~^^^^~61922^^^HIS^MR~45454/2017^^^Hospital^MR~^^^^~^^^^||Димитров^Християн^Петров||19970616|M|||||||||||||||||||||||||||||
PV1|1||Дейност по коремна хирургия^^^5300|||||0400001879^Колев^Никола^Йорданов|||||||||||
ORC|NW|1113750^R|^||||1^^^201709180212^201709190212|||||0400001879^Колев^Никола^Йорданов||||||||||||||||||
OBR|1|1113750^R|^|30341-2^СУЕ^LOINC|||201709180212|||||||||0400001879^Колев^Никола^Йорданов|1113750|^361922.2992521|||||||||1^^^201709180212^201709190212||||||||||201709180212|||
TQ1|1||||||||R^Routine
SPM|1|L682167||BLD^Кръв^HL70487|||||||||||||201709180212||||||||||||
OBR|2|1113750^R|^|57021-8^Кръвна картина с диференциално броене^LOINC|||201709180212|||||||||0400001879^Колев^Никола^Йорданов|1113750|^361922.2992520|||||||||1^^^201709180212^201709190212||||||||||201709180212|||
TQ1|1||||||||R^Routine
SPM|1|L682167||BLD^Кръв^HL70487|||||||||||||201709180212||||||||||||
```