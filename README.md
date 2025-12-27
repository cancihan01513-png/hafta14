# hafta14<img width="1583" height="733" alt="14 hafta" src="https://github.com/user-attachments/assets/aed5abab-2e44-43e2-b08b-d6385ef0daad" />

SELECT        sut_id, musteri_kodu, sut_fiyat, sut_lt, sut_tutar, tarih
FROM            alinan_sut
WHERE        (sut_lt <
                             (SELECT        AVG(alinan_sut.sut_lt) AS Expr1
                               FROM            alinan_sut AS alinan_sut_1))
////////////////////////////////////////////

SELECT        musteri_kodu, SUM(sut_lt) AS Expr1
FROM            alinan_sut
WHERE        (musteri_kodu = 229)
GROUP BY musteri_kodu
/////////////////////////////////////////////////////

SELECT        alinan_sut.musteri_kodu, alinan_sut.sut_tutar, verilen_urun.urun_tutar
FROM            alinan_sut INNER JOIN
                         verilen_urun ON alinan_sut.musteri_kodu = verilen_urun.musteri_kodu

SELECT        alinan_sut.musteri_kodu, SUM(alinan_sut.sut_tutar) AS Expr1, SUM(verilen_urun.urun_tutar) AS Expr2
FROM            alinan_sut INNER JOIN
                         verilen_urun ON alinan_sut.musteri_kodu = verilen_urun.musteri_kodu
GROUP BY alinan_sut.musteri_kodu
ORDER BY alinan_sut.musteri_kodu DESC
/////////////////////////////////////////////////////////////////////////

SELECT        musteri_kodu, SUM(sut_lt) AS Expr1
FROM            alinan_sut
GROUP BY musteri_kodu
///////////////////////////////////////////////////////////////////////
SELECT        AVG(SUM(sut_lt)) AS Expr1
FROM            (SELECT        musteri_kodu, SUM(sut_lt) AS Expr1
                          FROM            alinan_sut
                          GROUP BY musteri_kodu)

/////////////////////////////////////////////////////////////////
                  CREATE PROCEDURE  aylikhesabi(
	-- 
	@time1 datetime,
	@time2 datetime)
	
AS
BEGIN
SELECT        SUM(sut_tutar) AS Expr1
FROM            alinan_sut
WHERE        (tarih BETWEEN '2014-12-01' AND '2014-12-30')        
