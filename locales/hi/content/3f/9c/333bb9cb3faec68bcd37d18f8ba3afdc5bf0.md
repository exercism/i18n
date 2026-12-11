# परिचय

## नेटवर्क I/O

Tcl का `socket` कमांड TCP क्लाइंट और सर्वर चैनल बनाता है, जो फाइल चैनलों की तरह ही `gets`, `puts`, `chan configure` और `chan event` के साथ काम करते हैं।

### `socket -server` से TCP सर्वर बनाना

किसी पोर्ट पर आने वाले TCP कनेक्शन सुनने के लिए `socket` को `-server callback` दीजिए।
पोर्ट `0` देने पर ऑपरेटिंग सिस्टम कोई उपलब्ध अस्थायी पोर्ट चुन लेता है, और `-myaddr 127.0.0.1` कनेक्शनों को स्थानीय लूपबैक इंटरफेस तक सीमित कर देता है:

```tcl
proc onAccept {sock clientAddr clientPort} {
    chan configure $sock -blocking 0 -buffering line
    chan event $sock readable [list handleClient $sock]
}

set srv [socket -server onAccept -myaddr 127.0.0.1 0]
set port [lindex [chan configure $srv -sockname] 2]
```

`chan configure $srv -sockname` तीन एलिमेंट वाला एक ऐरे `{address hostname port}` लौटाता है, इसलिए इंडेक्स `2` ऑपरेटिंग सिस्टम द्वारा दिया गया वास्तविक पोर्ट नंबर देता है।

### TCP क्लाइंट के रूप में कनेक्ट करना

सर्वर से क्लाइंट कनेक्शन खोलने के लिए `socket ?-async? host port` इस्तेमाल कीजिए।
एक ही थ्रेड वाले इवेंट-ड्रिवन प्रोग्राम में (जैसे जब क्लाइंट और सर्वर एक ही `tclsh` प्रोसेस में चलते हैं), `-async` और `-blocking 0` दीजिए ताकि कोई भी पक्ष इवेंट लूप को न रोके:

```tcl
set cli [socket -async 127.0.0.1 $port]
chan configure $cli -blocking 0 -buffering line
```

### बफरिंग और इवेंट-ड्रिवन रिक्वेस्ट/रिस्पॉन्स

डिफॉल्ट रूप से सॉकेट `full` बफरिंग इस्तेमाल करते हैं, यानी `puts $sock "PING"` बफर भरने या सॉकेट बंद होने तक मेमोरी में पड़ा रह सकता है।
रिक्वेस्ट/रिस्पॉन्स सॉकेट पर `-buffering line` सेट कीजिए (या स्पष्ट रूप से `flush $sock` कॉल कीजिए) ताकि हर न्यूलाइन पर खत्म होने वाला संदेश तुरंत भेजा जाए:

```tcl
proc handleClient {sock} {
    if {[gets $sock line] >= 0} {
        puts $sock "ECHO: $line"
    } elseif {[eof $sock]} {
        chan event $sock readable {}
        close $sock
    }
}
```

`vwait` के साथ इवेंट लूप में प्रवेश कीजिए ताकि सर्वर का कनेक्शन स्वीकार करने वाला कॉलबैक और क्लाइंट के `readable` हैंडलर चल सकें, और काम पूरा होने पर क्लाइंट और सर्वर दोनों के सॉकेट बंद कर दीजिए।
