# निर्देश

एलोन के पास रिमोट से चलने वाली कारों का एक कलेक्शन है। आप इन कारों को कोड में बनाएँगे। हर कार पूरी बैटरी के साथ शुरू होती है, बटन दबाने पर हर बार एक तय दूरी तय करती है, और चलते हुए थोड़ी पावर खर्च करती है।

आपका मॉड्यूल एक क्लास लौटाता है, `RemoteControlCar`.

## 1. कार बनाइए

`RemoteControlCar` क्लास बनाइए।
इसका कंस्ट्रक्टर कार का नाम लेता है।
एक नई कार में ये चीज़ें होती हैं:

- `name`: कंस्ट्रक्टर को दिया गया नाम।
- `battery`: `100`, यानी बची हुई पावर का प्रतिशत।
- `distance`: `0`, यानी तय की गई दूरी मीटर में।

```moonscript
car = RemoteControlCar "Zippy"
car.name      -- "Zippy"
car.battery   -- 100
car.distance  -- 0
```

## 2. कार चलाइए

एक `drive` मेथड जोड़िए।
हर कॉल पर कार `20` मीटर चलती है और बैटरी का `1` प्रतिशत खर्च होता है।

अगर बैटरी में उतनी पावर नहीं बची है जितनी एक बार चलने में लगती है, तो कार नहीं चलती और बैटरी भी नहीं बदलती।

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\drive!
car.distance  -- 40
car.battery   -- 98
```

## 3. डिस्प्ले पढ़िए

एक `display_distance` मेथड जोड़िए जो `Driven <distance> metres` लौटाता है।

एक `display_battery` मेथड जोड़िए जो `Battery at <battery>%` लौटाता है, और जब बैटरी `0` पर हो तो `Battery empty` लौटाता है।

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\display_distance!  -- "Driven 20 metres"
car\display_battery!   -- "Battery at 99%"
```

## 4. कार को अपनी ज़रूरत के हिसाब से बनाइए

कंस्ट्रक्टर को एक वैकल्पिक दूसरा आर्गुमेंट लेने दीजिए: एक टेबल जिसमें `speed` और `drain` कीज़ हों।

- `speed` से तय होता है कि कार हर बार चलने पर कितने मीटर चलती है।
  इसे `speed` फील्ड में रखिए।
  डिफ़ॉल्ट `20` है।
- `drain` से तय होता है कि हर बार चलने पर बैटरी का कितना प्रतिशत खर्च होता है।
  इसे `drain` फील्ड में रखिए।
  डिफ़ॉल्ट `1` है।

दोनों में से कोई भी की छोड़ी जा सकती है, या पूरी टेबल ही छोड़ी जा सकती है।
`drive` मेथड को बदलिए ताकि वह इन फील्डों का उपयोग करे।

```moonscript
racer = RemoteControlCar "Bolt", {speed: 50, drain: 4}
racer\drive!
racer.distance  -- 50
racer.battery   -- 96

RemoteControlCar("Plain").speed  -- 20
```

## 5. कारों की गिनती कीजिए

यह ध्यान रखिए कि अब तक कितनी कारें बन चुकी हैं। इसके लिए `cars_built` नाम की एक क्लास प्रॉपर्टी रखिए जो `0` से शुरू हो।

हर कार को एक `serial` फील्ड दीजिए: सबसे पहले बनी कार का सीरियल `1` है, दूसरी का `2`, और इसी तरह।

एक `is_newest` मेथड जोड़िए। अगर इस कार के बाद कोई और कार नहीं बनी है तो यह `true` लौटाता है, वरना `false` लौटाता है।

```moonscript
-- assuming no cars have been built yet
first = RemoteControlCar "First"
second = RemoteControlCar "Second"

RemoteControlCar.cars_built  -- 2
first.serial                 -- 1
first\is_newest!             -- false
second\is_newest!            -- true
```

## 6. PIN से कार की सुरक्षा कीजिए

एक `set_pin` मेथड जोड़िए जो कार के लिए PIN रख लेता है। साथ ही एक `unlock` मेथड जोड़िए जो एक अनुमान लेता है और अगर वह कार के PIN से मेल खाता है तो `true` लौटाता है।
अगर अनुमान गलत हो, या कोई PIN सेट ही न किया गया हो, तो `unlock` `false` लौटाता है।

PIN निजी रहना चाहिए: इसे कार की या क्लास की किसी भी फील्ड में संग्रहीत नहीं किया जाना चाहिए।

```moonscript
car = RemoteControlCar "Zippy"
car\unlock "1234"   -- false
car\set_pin "1234"
car\unlock "0000"   -- false
car\unlock "1234"   -- true
```

## 7. रिमोट का बटन दीजिए

एक `button` मेथड जोड़िए जो एक फंक्शन लौटाता है।
उस फंक्शन को बिना किसी आर्गुमेंट के कॉल करने पर वही कार चलती है जिस पर यह मेथड कॉल किया गया था।

```moonscript
car = RemoteControlCar "Zippy"
press = car\button!

press!
press!
car.distance  -- 40
```
