
# TryHackMe: SQ5 - Silent Night Writeup

**Difficulty:** Hard
**Category:** Memory Forensics, Cryptography, Network Analysis
**Target IP:** `10.112.x.x` (Dynamic)

## 📖 Executive Summary
We are tasked with investigating the laptop of a user, Clara, whose device reached out to a suspicious server. We are provided with two artifacts: a multi-gigabyte memory dump (`memory.mem`) and a network capture (`capture.pcapng`). 

By analyzing the memory dump with Volatility, we identify a suspicious application (`DepotView.exe`) and a maliciously planted `VERSION.dll`. We extract the process memory to recover a session token. Using the network capture, we discover a TLS connection using a weak, 1024-bit RSA key. We factor the key using Fermat's factorization method, decrypt the TLS traffic, and use the extracted session token to decrypt an RC4-encrypted payload from the server, revealing the final flag.

---

## 🛠️ 1. Evidence Extraction & Preparation
We connect to the Windows VM via RDP with the Administrator credentials. The evidence is located in `C:\Users\Administrator\Desktop\artifacts`.

Because the `memory.mem` file is several gigabytes, we do not transfer it to our Kali machine. Instead, we use the pre-installed **Volatility 3** tool on the Windows machine to extract only the necessary process memory. We transfer the smaller `.pcapng` and the extracted memory dump to Kali using a Python upload server.

**Finding the suspicious process:**
We run `windows.pslist` to find the process ID (PID) of the depot utility:
```powershell
$vol = 'C:\Users\Administrator\Desktop\tools\volatility3-2.28.2\vol.py'
python $vol -f "$evidence\memory.mem" windows.pslist | Select-String 'DepotView.exe'
```
**Result:** PID `8844`.

**Dumping the process memory:**
```powershell
python $vol -f "$evidence\memory.mem" windows.memmap --pid 8844 --dump
```
This generates `pid.8844.dmp`. We upload this along with `capture.pcapng` to our Kali machine.

---

## 🔍 2. Memory Analysis & DLL Extraction
On our Kali machine, we analyze the process dump to find the first piece of the puzzle. 

**Finding the Session Token:**
We search the memory dump for strings. Windows uses UTF-16LE encoding. We run:
```bash
strings -a -el pid.8844.dmp | grep 'DEPOT_SESSION='
```
**Result:** `DEPOT_SESSION=CC7F-4E2A-91D3`

**Analyzing `VERSION.dll`:**
Searching the dump for `DepotToken` reveals a reference to a custom version field inside a planted `VERSION.dll`. This DLL hijacks the normal Windows version check. When the app requests the `DepotToken`, the malicious DLL reads the `DEPOT_SESSION` variable and XORs it against hardcoded bytes in the `.rdata` section to generate a decryption key.

---

## 🌐 3. Network Analysis & TLS Decryption
Now we turn to the `capture.pcapng` file. 

**1. Finding the Server:**
We use `tshark` to filter for TLS handshakes and extract Server Name Indication (SNI) fields:
```bash
tshark -r capture.pcapng -Y tls.handshake.extensions_server_name -T fields -e ip.dst -e tls.handshake.extensions_server_name | grep 'silent-night.thm'
```
We identify the server: `silent-night.thm`.

**2. Extracting the RSA Certificate:**
The connection uses TLS 1.2 with `TLS_RSA_WITH_AES_128_GCM_SHA256`. We extract the server's certificate:
```bash
tshark -r capture.pcapng -Y 'tls.handshake.type==11 && ip.addr==192.168.1.141' -T fields -e tls.handshake.certificate | xxd -r -p | openssl x509 -inform DER -noout -text
```
The certificate uses a **1024-bit RSA key**, which is weak.

**3. Fermat Factorization:**
The writeup notes that the prime factors `(p, q)` of the RSA modulus `n` are very close to each other. We can use **Fermat's Factorization Method** to break it:
*   Calculate \(a = \lceil\sqrt{n}\rceil\).
*   Calculate \(b = \sqrt{a^2 - n}\).
*   If \(b\) is an integer, then \(p = a - b\) and \(q = a + b\).
*   Using \(e = 65537\), we derive the private exponent \(d = e^{-1} \bmod (p-1)(q-1)\).

Because the connection uses the **Extended Master Secret** extension (TLS extension 23), the master secret is derived differently than standard TLS. It uses `PRF(pre_master, "extended master secret", SHA256(handshake_messages))`. 

To decrypt the traffic, we generate an `SSLKEYLOGFILE` containing the `CLIENT_RANDOM` and the derived master secret. 

*The provided `sq5_recover.py` script automates all of these cryptographic steps: it factors the modulus, reconstructs the private key, computes the Extended Master Secret, and decrypts the TLS stream.*

---

## 🔓 4. Decrypting the Payload (The Final Flag)
After the TLS decryption is complete, we can read the HTTP traffic. The laptop made a request:
`GET /manifest/latest`

The server responded with a JSON payload containing:
*   `cipher`: rc4
*   `key`: depot token
*   `encoding`: hex
*   `sealed`: `[long hex string]`

**Putting it together:**
1.  We take the `DEPOT_SESSION` token we found in memory (`CC7F-4E2A-91D3`).
2.  We use it as the **RC4 key**.
3.  We decode the `sealed` hex string into bytes and decrypt it using RC4.

The output of the script is the fully reconstructed flag:
```text
DEPOT_SESSION: CC7F-4E2A-91D3; VERSION.dll no offset 0x64000
TLS stream 84; fatoração de Fermat: 0 incrementos
Manifesto: 2.3 rc4 depot token
Prova reconstruída: THM{Th3_--------------------------------_Ar0unD}
```

---


