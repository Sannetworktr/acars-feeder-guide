# ACARS Feeder Guide

## Connect, verify and claim

1. Sign in, then open the [ACARS setup guide](https://www.sannetwork.net/connect/acars?lang=en). Choose your decoder or local source and name the station.
2. Create a sending connection for that receiver and data type. Apply the generated setup locally and start the sender. Keep existing keys, UUIDs and feed destinations.
3. In **Member → Stations**, verify an accepted upload from that connection. If **Check data flow** is available, use it to find the matching station.
4. Open the claim form, save the location and equipment, then confirm the station and its last-received time under **Stations**.

Keep your existing destinations and decoder configuration. Do not replace a global Ultrafeeder UUID. The setup does not enable redistribution of a third party's data.

### Run the small uploader

Download [san-radio-feeder.py](https://www.sannetwork.net/san-radio-feeder.py); Python 3 only. It prompts for your sending key without echoing it. Your existing decoder must produce the normalized JSON contract below; the uploader does not decode IQ or automatically convert arbitrary decoder output.

```sh
python3 san-radio-feeder.py --service acars --input decoded-acars.json
```

The file must contain current real messages; frequency is in Hz and timestamps are Unix seconds. The uploader sends changed snapshots and retries without changing your other feeds.

Share authorized conventional VHF ACARS observations from a dedicated receiver.


## Send data

Endpoint `POST https://ingest.sannetwork.net/api/contribute/acars`

Content type `application/json`

Supply the key through the `X-Ingest-Key` request header. Keep it in a local secret store or an environment variable and out of source control, URLs, logs and screenshots.

### Payload structure

The example below documents the shape only. Replace zero timestamps with current Unix seconds and use only real, authorized observations. Do not submit example records.

```json
{"now":0,"messages":[{"timestamp":0,"frequency":131550000,"protocol":"ACARS"}]}
```

The server accepts at most 100 recent messages in a JSON payload of up to 128 KiB. Do not submit messages your decoder flags as invalid.

Upload your own file after setting `SAN_INGEST_KEY` securely.

```bash
curl --fail-with-body --silent --show-error \
  -H "X-Ingest-Key: ${SAN_INGEST_KEY:?Set your SAN ingest key}" \
  -H 'Content-Type: application/json' \
  --data-binary '@acars.json' \
  'https://ingest.sannetwork.net/api/contribute/acars'
```

## Verify and troubleshoot

Use an ACARS-scoped key for conventional VHF ACARS. If your decoder produces ACARS carried over VDL2, follow the VDL2 / ACARS guide instead. Omit message text unless you have permission to redistribute it.

A successful response includes `ok: true` and `stationId`. For HTTP 401 or 403, check the key scope and account access. For HTTP 422, check the payload and timestamps. For HTTP 429, wait at least ten seconds before retrying. Submit only data you are authorized to share.


Updated 5 December 2026. Setup UI changes preserve existing ingest endpoints, validation, consent, ownership and feed destinations. Examples are documentation only; never upload synthetic observations to the public network.
