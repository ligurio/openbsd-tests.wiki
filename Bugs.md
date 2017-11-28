```
diff --git a/usr.sbin/bgpd/parse.y b/usr.sbin/bgpd/parse.y
index 0015d259e90..14d313ac45c 100644
--- a/usr.sbin/bgpd/parse.y
+++ b/usr.sbin/bgpd/parse.y
@@ -3171,7 +3171,7 @@ parseextcommunity(struct filter_extcommunity *c, char *t, char *s)
        u_int64_t        ullval;
        u_int32_t        uval;
        char            *p, *ep;
-       int              type, subtype;
+       int              type = 0, subtype = 0;

        if (parsesubtype(t, &type, &subtype) == 0) {
                yyerror("Bad ext-community unknown type");

```

- keynote(5) crash
```
# keynote verify -l keynote
Segmentation fault (core dumped)

#0  0x00000899d7d1e639 in keynote_parse_assertion (buf=Variable "buf" is not available.
) at ctype.h:157
157             return (_c == -1 ? 0 : ((_ctype_ + 1)[(unsigned char)_c] & _S));
(gdb) bt
#0  0x00000899d7d1e639 in keynote_parse_assertion (buf=Variable "buf" is not available.
) at ctype.h:157
#1  0x00000899d7d1d99a in kn_add_assertion (sessid=Variable "sessid" is not available.
) at /usr/src/lib/libkeynote/auxil.c:383
#2  0x00000899d7d065bd in keynote_verify (argc=3, argv=0x7f7ffffdf450) at /usr/src/usr.bin/keynote/../../lib/libkeynote/keynote-verify.c:257
#3  0x00000899d7d089e8 in main (argc=Variable "argc" is not available.
) at /usr/src/usr.bin/keynote/../../lib/libkeynote/keynote-main.c:61
Current language:  auto; currently minimal
(gdb)
```

- 75 make(1) crashes
- 1 hostapd(8) crash