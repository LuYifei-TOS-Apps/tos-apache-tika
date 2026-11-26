# Apache Tika for TOS 7

Apache Tika Server extracts text and metadata from documents submitted over HTTP. This release packages the upstream Apache Tika 4.2.0 minimal image for x86_64 and aarch64. It is intended for LAN clients and document-processing pipelines.

Install the archive for your NAS architecture in App Center and wait for the application to start. Replace `NAS` with its address and run this extraction example.

```sh
printf '<html><body><p>hello from Tika</p></body></html>' | curl --fail --silent --show-error \
  -X PUT -H 'Content-Type: text/html; charset=UTF-8' --data-binary @- http://NAS:19150/tika/text
```

The response contains `hello from Tika`. Use `PUT /detect` to detect a media type and `PUT /rmeta` for recursive metadata. The server runs as UID and GID 35002 and uses container temporary storage during parsing. Preserve inputs and outputs in the calling application. The minimal image provides standard parsers, such as PDF and HTML, and omits optional native OCR dependencies.

Tika accepts document uploads without application-level authentication. Restrict TCP port 19150 to trusted callers or place it behind an authenticated TLS proxy.

[Privacy policy](PRIVACY.md) · [Upstream documentation](https://tika.apache.org/) · [Upstream Docker image](https://github.com/apache/tika-docker) · [Apache License 2.0](https://github.com/apache/tika/blob/main/LICENSE.txt) · [Packaging notice](LICENSE)
