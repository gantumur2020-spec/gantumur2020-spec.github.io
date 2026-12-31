Цахилгааны инженерчлэл хөтөлбөр — бүх хичээлийн портал
Хаяг: https://gantumur2020-spec.github.io/
Repository: gantumur2020-spec/gantumur2020-spec.github.io (main салбарын үндсэн хавтас)

Хичээлүүд (хаяг өөрчлөгдөөгүй):
  Бакалавр  I.EEA306  https://gantumur2020-spec.github.io/EEA-306/
  Бакалавр  I.EEA310  (удахгүй) https://gantumur2020-spec.github.io/EEA-310/
  Магистр   I.EEM702  https://gantumur2020-spec.github.io/IEEM702/
  Магистр   I.GSA702  https://gantumur2020-spec.github.io/GSA702/
  Магистр   LEEA704   https://gantumur2020-spec.github.io/IEEA704/
  Магистр   I.EEA709  https://gantumur2020-spec.github.io/IEEA709/
  Магистр   I.EEA721  https://gantumur2020-spec.github.io/IEEA721/
  Магистр   I.EEA731  (удахгүй) https://gantumur2020-spec.github.io/IEEA731/
  Магистр   I.EEA732  https://gantumur2020-spec.github.io/IEEA732/
  Магистр   I.EEA734  (удахгүй) https://gantumur2020-spec.github.io/IEEA734/
  Магистр   I.EEA735  (удахгүй) https://gantumur2020-spec.github.io/IEEA735/
  Магистр   I.EEA736  (удахгүй) https://gantumur2020-spec.github.io/IEEA736/
  Магистр   I.EEA737  (удахгүй) https://gantumur2020-spec.github.io/IEEA737/
  Магистр   I.EEA738  (удахгүй) https://gantumur2020-spec.github.io/IEEA738/
  Магистр   I.EEA739  (удахгүй) https://gantumur2020-spec.github.io/IEEA739/
  Доктор    I.EEA801  https://gantumur2020-spec.github.io/IEEA801/
  Доктор    I.EEA802  https://gantumur2020-spec.github.io/IEEA802/
  Доктор    I.EEA805  https://gantumur2020-spec.github.io/IEEA805/
  Доктор    I.EEA806  https://gantumur2020-spec.github.io/IEEA806/
  Доктор    I.EEA808  https://gantumur2020-spec.github.io/IEEA808/
  Доктор    I.EEA809  https://gantumur2020-spec.github.io/IEEA809/
  Доктор    I.EEA810  https://gantumur2020-spec.github.io/IEEA810/
  Доктор    I.EEA815  https://gantumur2020-spec.github.io/IEEA815/
  Доктор    I.EEA817  https://gantumur2020-spec.github.io/IEEA817/
  Доктор    I.EEA819  https://gantumur2020-spec.github.io/IEEA819/
Шинэ хичээл нэмэхдээ index.html доторх "const C=[...]" жагсаалтад нэг мөр нэмнэ (lvl: bak/mag/doc).
Удахгүй гэсэн хичээл бэлэн болмогц index.html доторх тухайн мөрөөс (жишээ нь eea734) "soon": true-г устгаж, "lec"-д 12 лекцийн нэрийг бичнэ.
Хаяг (url) нь репогийн нэртэй таарах ёстой: репог өөр нэрээр үүсгэвэл тухайн мөрийн "url"-ыг засна.

Нэвтрэлт
- Портал нээгдэхэд нууц үг асууна (кодонд зөвхөн SHA-256 хаш хадгалагдсан).
- Нэвтэрсний дараа портал бүх хичээлийн "<түлхүүр>.tpw"-д нууц үгийг (sessionStorage) бичнэ.
  Порталаас хичээл рүү ижил цонхоор ороход хичээл багшийн эрхээр автоматаар нэвтэрнэ.
- Хичээлийн серверийн (Apps Script) багшийн нууц үг (PW) энэ нууц үгтэй ижил байх ёстой.
- Нууц үгийг солихдоо index.html доторх GATE_H-д шинэ нууц үгийн SHA-256 хашийг бичнэ.
