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

Client API v2
```
ALTER TABLE tools ADD time integer;
ALTER TABLE tools ADD "idleState" integer;

UPDATE tools SET time = 10000 WHERE "toolType"=1;
UPDATE tools SET time = 200 WHERE "toolType"=0;
UPDATE tools SET "idleState" = 1;

ALTER TABLE tools ALTER COLUMN time SET NOT NULL;
ALTER TABLE tools ALTER COLUMN "idleState" SET NOT NULL;
```