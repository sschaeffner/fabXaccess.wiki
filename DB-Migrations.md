Qualification.colour

```
ALTER TABLE qualifications ADD colour character varying(8) NOT NULL DEFAULT '#FF0000';
```

Devices.backupBackendUrl
```
ALTER TABLE devices ADD "backupBackendUrl" character varying(256) NOT NULL DEFAULT '';
```

Qualification.orderNr
```
ALTER TABLE qualifications ADD "orderNr" integer NOT NULL DEFAULT 0;
```