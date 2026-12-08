# Lab 6: NTN Initial Access and RRC Connection Setup (Student Guide)

## 1. Lab Objectives

In this lab, you will use the OAI RFsimulator to create a transparent LEO satellite channel and observe how a UE performs synchronization, reads system information, completes Random Access, and establishes an RRC connection in an NTN environment with long propagation delay and Doppler shift.

This lab ends when `RRCSetupComplete` and `RRC_CONNECTED` are observed. Later procedures such as NAS Registration, PDU Session establishment, and user-plane traffic are outside the scope of this lab.

The main procedure is:

```text
Load the LEO satellite channel model
→ Cell search / initial synchronization
→ MIB / SIB1 / SIB19
→ Msg1 PRACH
→ Msg2 RAR
→ Msg3 RRCSetupRequest
→ Msg4 RRCSetup
→ RRCSetupComplete
→ RRC_CONNECTED
```

## 2. Files Produced in This Lab

You will start the gNB, T-tracer recorder, and NR UE and produce the following files from the same experiment run:

| File | Purpose |
|---|---|
| `Lab6-NTN-ue.log` | Observe initial synchronization, SIB19, satellite delay, Doppler, Random Access, and the RRC state. |
| `Lab6-NTN-gnb.log` | Cross-check the gNB, LEO channel model, and RFsimulator state when necessary. |
| `Lab6-NTN-macnr.pcap` | Use Wireshark to inspect MIB, SIB1, SIB19, RAR, and RRC messages. |

Complete the data collection and confirm that RRC Setup succeeded before analyzing your log and PCAP files.

## 3. Prerequisites

Before starting the lab, confirm that:

1. The OAI gNB and NR UE have been built.
2. All commands below are executed from the `openairinterface5g` root directory.

This lab does not analyze Core procedures. The Core is started only to allow the normal SA UE procedure to run reliably.
## 4. Start the NTN System and Collect Data

### 4.1 Create the output directory

```bash
cd openairinterface5g
mkdir -p lab6-artifacts
```

Use three terminals and start the components in this order:

```text
Terminal A: gNB
Terminal B: T-tracer recorder
Terminal C: NR UE
```

### 4.2 Terminal A: Start the NTN gNB

From the `openairinterface5g` root directory, run:

```bash
sudo -E env RFSIMULATOR=server stdbuf -oL -eL \
  ./cmake_targets/ran_build/build/nr-softmodem \
  -O ci-scripts/conf_files/gnb.sa.band254.u0.25prb.rfsim.ntn-leo.conf \
  --rfsim \
  --gNBs.[0].plmn_list.[0].mcc 208 \
  --gNBs.[0].plmn_list.[0].mnc 95 \
  --gNBs.[0].tracking_area_code 40960 \
  --gNBs.[0].amf_ip_address.[0].ipv4 192.168.70.133 \
  --gNBs.[0].NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NG_AMF 192.168.70.129 \
  --gNBs.[0].NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NGU 192.168.70.129 \
  --T_stdout 2 \
  2>&1 | tee lab6-artifacts/Lab6-NTN-gnb.log
```

When the following message appears, leave this terminal running and continue to the next step:

```text
T tracer: waiting for connection on 0.0.0.0:2021
```

### 4.3 Terminal B: Start the T-tracer recorder

Open another terminal, enter the `openairinterface5g` root directory, and run:

```bash
./cmake_targets/ran_build/build/common/utils/T/tracer/record \
  -d common/utils/T/T_messages.txt \
  -o lab6-artifacts/Lab6-NTN.raw \
  -on WIRESHARK
```

After the recorder connects, the gNB will continue starting. Wait until Terminal A displays:

```text
Running as server waiting opposite rfsimulators to connect
```

### 4.4 Terminal C: Start the NTN NR UE

In a third terminal, enter the `openairinterface5g` root directory and run:

```bash
sudo -E stdbuf -oL -eL \
  ./cmake_targets/ran_build/build/nr-uesoftmodem \
  -O targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf \
  --band 254 \
  -C 2488400000 \
  --CO -873500000 \
  -r 25 \
  --numerology 0 \
  --ssb 60 \
  --rfsim \
  --rfsimulator.serveraddr 127.0.0.1 \
  --rfsimulator.prop_delay 20 \
  --rfsimulator.options chanmod \
  --time-sync-I 0.1 \
  --ntn-initial-time-drift -46 \
  --initial-fo 57340 \
  --cont-fo-comp 2 \
  2>&1 | tee lab6-artifacts/Lab6-NTN-ue.log
```

Do not omit `prop_delay` or `chanmod`. The UE must load the LEO channel model that matches the gNB so that it can decode the PBCH under the simulated delay and Doppler conditions.

### 4.5 Confirm the RRC Setup result

Run the following command in a fourth terminal, or after stopping the UE:

```bash
grep -nE \
'SAT_LEO|propagation delay|Doppler|Initial sync successful|SIB1 decoded|SIB19|4-Step RA procedure succeeded|Received NR_RRCSetup|State = NR_RRC_CONNECTED|Generating RRCSetupComplete' \
lab6-artifacts/Lab6-NTN-ue.log
```

At minimum, you must find the following evidence:

```text
Initial sync successful
Found SIB19
4-Step RA procedure succeeded
Received NR_RRCSetup
State = NR_RRC_CONNECTED
Generating RRCSetupComplete
```

### 4.6 Stop the components

When data collection is complete, press `Ctrl+C` in each terminal in this order:

1. NR UE
2. T-tracer recorder
3. gNB

### 4.7 Convert the T-tracer raw file to PCAP

From the `openairinterface5g` root directory, run:

```bash
./cmake_targets/ran_build/build/common/utils/T/tracer/macpdu2wireshark \
  -d common/utils/T/T_messages.txt \
  -i lab6-artifacts/Lab6-NTN.raw \
  -no-bind \
  -to-file lab6-artifacts/Lab6-NTN-macnr.pcap
```

Check the generated files:

```bash
ls -lh lab6-artifacts/Lab6-NTN*
```

At minimum, the following files should exist:

```text
Lab6-NTN-gnb.log
Lab6-NTN-ue.log
Lab6-NTN.raw
Lab6-NTN-macnr.pcap
```

## 5. Submission Format

Use the log and PCAP files generated by your own experiment for every step. Each screenshot must show enough context to identify the relevant log line, Wireshark frame, or expanded field. Add a brief explanation below each screenshot. You do not need to draw boxes or arrows on the screenshots.

## 6. Task 1: LEO Channel and Initial Synchronization — 15 points

This task uses the UE log to confirm that the UE loaded the LEO satellite channel model and completed initial synchronization in the presence of delay and Doppler shift. These are internal RFsimulator and UE PHY states and cannot be proven using only the MAC-NR PCAP.

### Step 1: Find the LEO channel and synchronization evidence

From the `openairinterface5g` root directory, run:

```bash
grep -nE \
'SAT_LEO_TRANS|propagation delay|Downlink delay|Initial sync successful' \
lab6-artifacts/Lab6-NTN-ue.log | head -n 10
```

Your screenshot must include:
- `SAT_LEO_TRANS`
- Satellite orbit height
- `propagation delay`
- The first `Downlink delay` and `Doppler shift SAT->UE`
- `Initial sync successful` and the PCI

Record the values from your log:
![](lab6-files/Pasted%20image%2020261208164859.png)
*LEO Channel logs*

```text
Satellite orbit height = 600 km
Configured propagation delay = 20 ms
Observed downlink delay = 18.885125 ms
Observed DL Doppler shift = 57.341459 kHz
PCI = 0
```

Submit the screenshot and briefly answer:

1. What do `propagation delay` and the first `Downlink delay` represent? Why might their values not be exactly the same?
> Line 76 shows the simulator’s configured propagation delay of 20 ms. Line 86 shows the first downlink travel time calculated by the LEO channel model, 18.885125 ms. As the satellite moves, the signal path length changes, so the modeled delay can differ from the configured value.

2. Which line proves that the UE successfully found and synchronized with the cell?
> UE log line 99 reports Initial sync successful, PCI: 0, confirming that the UE synchronized with the cell whose physical cell ID is 0.

Scoring: complete log screenshot, 3 points; five correct values, 5 points; two reasonable explanations, 7 points.

## 7. Task 2: NR and NTN System Information — 20 points

### Step 1: Find MIB and SIB1 — 8 points

Open your `Lab6-NTN-macnr.pcap` in Wireshark and enter this display filter:

```wireshark
nr-rrc.mib_element || nr-rrc.systemInformationBlockType1_element
```

Select one MIB packet and one SIB1 packet. Expand the following fields:

```text
MIB:
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-BCH-Message
→ mib

SIB1:
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-DL-SCH-Message
→ systemInformationBlockType1
```

Submit one screenshot for MIB and one for SIB1, then record:

![](lab6-files/Pasted%20image%2020261208150406.png)
*MIB Frame*

![](lab6-files/Pasted%20image%2020261208150427.png)
*SIB1 Frame*

```text
MIB frame number = 19
MIB transport channel = BCH
SIB1 frame number = 20
SIB1 transport channel = DL-SCH
SIB1 trackingAreaCode = 40960 (00a000 in hex)
```

Briefly answer below the screenshots:

1. Why do MIB and SIB1 appear repeatedly in the PCAP instead of only once?
> The base station broadcasts them regularly so devices can receive them whenever they join the cell or if they miss an earlier broadcast.
2. Even in an NTN experiment, why must the UE obtain MIB and SIB1 before continuing the access procedure?
> The MIB tells the UE how to find SIB1. SIB1 gives it the basic settings for accessing the cell and tells it when to listen for SIB19, which provides the satellite timing information.

Scoring: two correctly expanded screenshots, 3 points; five correct fields, 2 points; two reasonable explanations, 3 points.

### Step 2: Find SIB19 — 12 points

First enter the following Wireshark display filter:

```wireshark
nr-rrc
```

Press `Cmd + F` on macOS or `Ctrl + F` on Windows/Linux. Select `Packet details` and `String`, then search for:

```text
sib19
```

Expand the following path:

```text
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-DL-SCH-Message
→ systemInformation
→ sib-TypeAndInfo
→ sib19-v1700
→ ntn-Config-r17
```

Your screenshot must show the SIB19 hierarchy and the main fields under `ntn-Config-r17`. Record:

![](lab6-files/Pasted%20image%2020261208151148.png)
*SIB19 Frame*

```text
SIB19 frame number = 3780
Transport channel = DL-SCH
ntn-UlSyncValidityDuration-r17 = s5
cellSpecificKoffset-r17 = 40
ta-Common-r17 = 4623551
ta-CommonDrift-r17 = -230429
ephemerisInfo-r17 type = positionVelocity-r17
```

Next, confirm from the UE log that the UE received SIB19 and calculated NTN compensation:

```bash
grep -n -m1 'Found SIB19' \
  lab6-artifacts/Lab6-NTN-ue.log

grep -n -m1 'timing_advance_ntn:' \
  lab6-artifacts/Lab6-NTN-ue.log | fold -w 110
```

![](lab6-files/Pasted%20image%2020261208152300.png)
*UE logs*

Submit one Wireshark screenshot and one UE log screenshot, then briefly answer:

1. Compared with MIB and SIB1, what additional type of information does SIB19 provide?
> It gives the UE the satellite’s position and velocity, plus timing settings for the satellite link.
2. Why does an NTN UE need timing/drift and satellite position/velocity information?
> As the satellite moves, the signal’s travel time and frequency shift change. The UE uses this information to adjust when it transmits and at what frequency.
3. Does Wireshark's `cellSpecificKoffset-r17` correspond to `k_offset` in the UE log? What does this comparison prove?
> Yes. Wireshark shows cellSpecificKoffset-r17 = 40, and the UE log shows k_offset = 40 ms (40 slots). At 15 kHz, each slot is 1 ms. The match confirms that the UE used the scheduling offset broadcast in SIB19.

Scoring: SIB19 Wireshark screenshot, 2 points; UE log screenshot, 2 points; seven correct fields, 4 points; three reasonable explanations, 4 points.

## 8. Task 3: Random Access — 20 points

### Step 1: Find Msg1 PRACH — 10 points

First, locate PRACH transmissions in the UE log:

```bash
grep -nE 'PRACH' \
  lab6-artifacts/Lab6-NTN-ue.log
```

The UE may transmit PRACH more than once if the first access attempt is not completed. Record the `frame.slot` and `preambleIndex` of each actual transmission in the log, then identify the final transmission that matches the gNB tracer and RAR:

![](lab6-files/Pasted%20image%2020261208153259.png)
*NTN logs*

```text
Number of PRACH transmissions in UE log = 266
Successful-chain PRACH frame.slot = 965.4
Successful-chain preambleIndex = 30
```

In Wireshark, clear the display filter. Press `Cmd + F` or `Ctrl + F`, select `Packet details` and `String`, and search for:

```text
RACH Preamble chosen
```

Record:
![](lab6-files/Pasted%20image%2020261208154415.png)
*RACH Preamble chosen - Wireshark*

```text
PRACH tracer frame number = 9342
RAPID = 30
RACH Attempt Number = 0
```

Submit one UE log screenshot and one Wireshark screenshot, then briefly answer:

1. Which `preambleIndex` in the UE log matches the `RAPID` in the gNB tracer? What does this comparison indicate?
> The UE’s preambleIndex 30 matches the tracer’s RAPID 30. The gNB log also records detecting preamble 30 at 965.4.
2. If the UE log contains multiple PRACH transmissions but the gNB tracer shows only one RAPID, can you conclude that the other PRACH transmissions were never sent? Why or why not?
> No. The UE log records what it transmitted. The gNB trace can miss a transmission if the gNB fails to detect it.

Scoring: two screenshots, 4 points; six correct fields, 3 points; two reasonable explanations, 3 points.

### Step 2: Find Msg2 RAR — 10 points

In Wireshark, press `Cmd + F` or `Ctrl + F`. Select `Packet details` and `String`, then search for:

```text
MAC-NR RAR
```

If it is not found, search for `RAPID` and select the packet decoded as `MAC-NR RAR`. Expand the RAR and record:

![](lab6-files/Pasted%20image%2020261208154725.png)
*MAC-NR RAR - Wireshark*

```text
RAR frame number = 9344
RA-RNTI = 59
RAPID = 30
Timing Advance = 30
Temporary C-RNTI = 25113 (0x6219 in hex)
```

Submit one screenshot with the RAR fields expanded, then briefly answer:

1. Does the RAR `RAPID` match the `preambleIndex` from the successful chain in Step 1? What does this indicate?
> Yes. The RAR’s RAPID and the UE’s preambleIndex are both 30. This shows that the gNB’s reply matches the preamble the UE sent.
2. What is the purpose of the `Temporary C-RNTI` assigned by the gNB in the RAR? In which later RRC message should the same RNTI appear again?
> The Temporary C-RNTI gives the UE a temporary ID during random access. The same ID, 0x6219, appears in the MAC context of Msg3 RRCSetupRequest in Wireshark frame 9350.

Scoring: RAR screenshot, 3 points; five correct fields, 4 points; two reasonable explanations, 3 points.

## 9. Task 4: RRC Connection Setup — 20 points

### Step 1: Find Msg3 RRCSetupRequest — 5 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetupRequest_element
```

Select the result and expand:

```text
MAC-NR UL-SCH
→ Context
→ NR Radio Resource Control (RRC) protocol
→ UL-CCCH-Message
→ rrcSetupRequest
```

Submit one screenshot with `RRCSetupRequest` expanded and record:

![](lab6-files/Pasted%20image%2020261208155200.png)
*RRCSetupRequest - Wireshark*

```text
RRCSetupRequest frame number = 9350
Context RNTI = 25113
ue-Identity type = randomValue (1)
establishmentCause = mo-Signalling (3)
```

Briefly answer below the screenshot:

1. Does the `Context RNTI` match the RAR `Temporary C-RNTI` from Task 3, Step 2? What does this comparison indicate?
> The RNTI matches the Temporary C-RNTI from Task 3, linking Msg3 to the same random access attempt. Msg3 requests a connection.
2. Can the RRC connection be considered complete when only `RRCSetupRequest` has been observed? Why or why not?
> The setup still requires the gNB’s RRCSetup and the UE’s RRCSetupComplete.

Scoring: screenshot, 2 points; four correct fields, 1 point; two reasonable explanations, 2 points.

### Step 2: Find Msg4 RRCSetup — 6 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetup_element
```

Select the result and expand:

```text
MAC-NR DL-SCH
→ Context
→ NR Radio Resource Control (RRC) protocol
→ DL-CCCH-Message
→ rrcSetup
→ radioBearerConfig
```

Your screenshot must show `Contention Resolution`, `Context RNTI`, `rrc-TransactionIdentifier`, and `srb-ToAddModList`. Record:

![](lab6-files/Pasted%20image%2020261208155350.png)
*nr-rrc.rrcSetup_element - Wireshark*

```text
RRCSetup frame number = 9351
Context RNTI = 25113
rrc-TransactionIdentifier = 3
Contention Resolution present = Yes
SRB identity = 1
```

Briefly answer below the screenshot:

1. Is this message sent from the UE to the gNB or from the gNB to the UE? What role does it play in the four-step Random Access/RRC Setup procedure?
> Msg4 goes from the gNB to the UE. The contention resolution identity lets the UE verify that the reply is for its request.
2. `Contention Resolution` and `RRCSetup` appear in the same downlink message, which also contains SRB1 and `masterCellGroup`. What is the gNB completing or configuring here?
> In frame 9351, the gNB sends the contention resolution identity so the UE can match Msg4 to its Msg3. In the same frame, `RRCSetup` configures SRB1 for later signaling and provides the UE’s radio settings in `masterCellGroup`.

Scoring: screenshot, 2 points; five correct fields, 1 point; two reasonable explanations, 3 points.

### Step 3: Find RRCSetupComplete — 5 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetupComplete_element
```

Select the result and expand:

```text
MAC-NR UL-SCH
→ Context
→ RLC-NR
→ PDCP-NR
→ NR Radio Resource Control (RRC) protocol
→ UL-DCCH-Message
→ rrcSetupComplete
```

Your screenshot must show `UL-SCH`, `Context RNTI`, the PDCP uplink/SRB1 context, `rrcSetupComplete`, and the transaction ID. Record:

![](lab6-files/Pasted%20image%2020261208155602.png)
*Wireshark shows zero frames matching the RRCSetupComplete filter.*

```text
RRCSetupComplete frame number = Unavailable in this capture
Context RNTI = Unavailable in this capture
rrc-TransactionIdentifier = Unavailable in this capture
selectedPLMN-Identity = Unavailable in this capture
```

Briefly answer below the screenshot:

1. Do this packet's RNTI and transaction ID match the earlier RAR and RRCSetup? What does this prove?
> Frame 9344 assigned temporary C-RNTI `0x6219`, and frame 9351 carried transaction ID `3`. Those are the expected values for this exchange. With zero decoded `RRCSetupComplete` frames, the match cannot be verified. UE log line 822 shows that the UE generated the message. The gNB logged a Msg4 failure for `0x6219` at line 1413, so delivery remains unconfirmed.
2. Which procedure is completed by `RRCSetupComplete`? Even if it carries a `dedicatedNAS-Message`, can you conclude that 5GC Registration is complete?
> RRCSetupComplete finishes the RRC connection establishment procedure. A NAS Registration Request carried inside it starts a separate 5G Core registration procedure.

Scoring: screenshot, 2 points; four correct fields, 1 point; two reasonable explanations, 2 points.

### Step 4: Confirm the RRC state — 4 points

Run:

```bash
grep -nE \
'4-Step RA procedure succeeded|Received NR_RRCSetup|State = NR_RRC_CONNECTED|Generating RRCSetupComplete' \
lab6-artifacts/Lab6-NTN-ue.log
```

Submit one UE log screenshot containing all four lines and record their line numbers:
![](lab6-files/Pasted%20image%2020261208160133.png)
*RRC state logs*

```text
4-Step RA procedure succeeded = line 817
Received NR_RRCSetup = line 818
State = NR_RRC_CONNECTED = line 820
Generating RRCSetupComplete = line 822
```

Briefly answer below the screenshot:

1. Why is `4-Step RA procedure succeeded` alone insufficient to prove that RRC Connection Setup is complete?
> Line 817 confirms that the UE resolved contention at the MAC layer. RRC has its own signaling steps. Line 818 shows the UE received `RRCSetup`, and line 822 shows it generated `RRCSetupComplete` on SRB1.
2. What does `State = NR_RRC_CONNECTED` prove? Does it also prove that 5GC Registration and PDU Session establishment are complete?
> Line 820 proves that the UE entered the connected radio state for this attempt. Line 821 shows it generated a NAS Registration Request. Confirming that 5G Core registration and PDU session establishment succeeded requires separate signaling for each procedure.

Scoring: screenshot, 1 point; four correct line numbers, 1 point; two reasonable explanations, 2 points.

## 10. Task 5: The Complete NTN Procedure, Compared With Terrestrial NR — 25 points

Tasks 1 to 4 asked you to locate individual pieces of evidence. This task asks you to assemble them into one picture, and then to decide what NTN actually changed.

### Step 1: Draw the NTN initial access MSC — 10 points

Using the evidence collected in Tasks 1 to 4, draw a Message Sequence Chart between `UE` and `gNB`. Use the same two-lifeline format you used in Lab 5. Include the following events in the correct order and with the correct arrow direction:

1. LEO channel, propagation delay, and Doppler shift
2. Cell Search / Initial Synchronization
3. MIB, SIB1, and SIB19
4. Msg1 PRACH
5. Msg2 RAR
6. Msg3 RRCSetupRequest
7. Msg4 RRCSetup / Contention Resolution
8. RRCSetupComplete
9. `NR_RRC_CONNECTED`

Label every message with the evidence you recorded for it: a UE log line number or a Wireshark frame number. You may draw by hand or use Mermaid, draw.io, or another tool.

![](lab6-files/IMG_6103.jpeg)
*NTN diagram*

Scoring: correct order, 4 points; correct arrow directions and UE/gNB roles, 3 points; evidence labelled on every message, 3 points.

### Step 2: Compare against the terrestrial procedure — 10 points

The chart below is the terrestrial initial access procedure you analyzed in Lab 5, on the band 78 rfsim setup used there. Use it as the reference for this step, together with your own Lab 5 work.

```mermaid
sequenceDiagram
    participant UE
    participant gNB
    Note over UE: Cell Search / Initial Synchronization
    gNB-->>UE: MIB / SIB1 broadcast
    UE->>gNB: Msg1 PRACH
    gNB-->>UE: Msg2 RAR (Temporary C-RNTI, Timing Advance)
    UE->>gNB: Msg3 RRCSetupRequest
    gNB-->>UE: Msg4 RRCSetup + Contention Resolution
    UE->>gNB: RRCSetupComplete
    Note over UE: State = RRC_CONNECTED
```

Place your Lab 6 chart next to this one and complete the table below. For every row, state what each lab shows, mark whether the two are the same or different, and name the evidence in your own Lab 6 data that supports your answer.

| Item                                      | Lab 5 (terrestrial)                                                                                        | Lab 6 (NTN LEO)                                                             | Same or different | Your Lab 6 evidence                           |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- | ----------------- | --------------------------------------------- |
| Message sequence and message names        | Msg1 PRACH → Msg2 RAR → Msg3 RRCSetupRequest → Msg4 RRCSetup with contention resolution → RRCSetupComplete | Same sequence. The UE generated RRCSetupComplete, with delivery unverified. | Same procedure    | Frames 9342, 9344, 9350, 9351. UE line 822.   |
| System information the UE must read       | MIB and SIB1                                                                                               | MIB, SIB1, and SIB19                                                        | Different         | Frames 19, 20, and 3780                       |
| Timing relationship between Msg2 and Msg3 | 4.5 ms (9 slots at 30 kHz subcarrier spacing)                                                              | 48 ms, including the NTN scheduling offset                                  | Different         | Frames 9344 and 9350. UE line 807.            |
| Number of Msg1 transmissions              | 1                                                                                                          | 266                                                                         | Different         | Count of "PRACH UE" entries in the UE log     |
| Source of the timing advance              | Timing adjustment from the RAR                                                                             | Timing compensation from SIB19, plus a RAR adjustment                       | Different         | SIB19 frame 3780, UE line 807, RAR frame 9344 |
| Final RRC state                           | RRC_CONNECTED. SetupComplete captured in frame 498.                                                        | RRC_CONNECTED on the UE. SetupComplete delivery is unverified.              | Same UE state     | UE lines 820 and 822                          |

Scoring: six rows completed and correct, 6 points; evidence named for every row, 4 points.

### Step 3: Separate protocol differences from parameter differences — 5 points

Answer briefly below your table:

1. Which rows of your table are differences in the RRC/MAC procedure itself, and which are only differences in parameters, timing, or the radio channel? Justify each answer in one sentence.

   - Both labs follow the same message sequence through Msg4, after which the UE generates RRCSetupComplete.
   - Acquiring system information adds an RRC step in Lab 6, where the UE reads SIB19 before Msg1 to obtain satellite position, velocity, and timing information.
   - The Msg2-to-Msg3 interval changes with scheduling, from 4.5 ms in Lab 5 to 48 ms in Lab 6, including the 40 ms NTN offset recorded at UE line 807.
   - The Msg1 count depends on which attempts are counted, since Lab 6 recorded 266 transmissions across the run but the selected procedure used one Msg1 (UE line 810), as in Lab 5.
   - For timing advance, Lab 6 adds a calculation before Msg1 using SIB19 to compensate for satellite propagation (UE line 807), and both labs still use the timing adjustment in Msg2.
   - The RRC state transition is the same in both labs, with each UE entering RRC_CONNECTED after receiving RRCSetup.

2. Both labs end at `RRC_CONNECTED`. Does the state mean the same thing in both? State what it proves and what it does not prove in each case.

   Yes. Lab 5 UE line 90 and Lab 6 UE line 820 each show that the UE entered the connected radio state. Lab 5 also captures the uplink `RRCSetupComplete` in frame 498. In Lab 6, UE line 822 shows that the UE generated the message, but delivery to the gNB remains unconfirmed. In both labs, confirming 5G Core registration or PDU session establishment requires separate NAS signaling.

Scoring: correct separation with justification, 3 points; correct explanation of `RRC_CONNECTED`, 2 points.

## 11. Total

| Task | Points |
|---|---:|
| Task 1: LEO channel and initial synchronization | 15 |
| Task 2: NR and NTN system information | 20 |
| Task 3: Random Access | 20 |
| Task 4: RRC Connection Setup | 20 |
| Task 5: Complete procedure and comparison with terrestrial NR | 25 |
| **Total** | **100** |
