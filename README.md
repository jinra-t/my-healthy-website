<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>รวมเมนูอาหารเพื่อสุขภาพ</title>
    <style>
        html { scroll-behavior: smooth; }
        body {
            font-family: 'Sarabun', 'Arial', sans-serif;
            line-height: 1.7;
            margin: 0;
            padding: 0;
            background-color: #f9f9f9;
            color: #333;
        }
        .container {
            width: 80%;
            max-width: 900px;
            margin: 20px auto;
            padding: 20px;
            background-color: #ffffff;
            border-radius: 10px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
        }
        header {
            text-align: center;
            padding-bottom: 20px;
            border-bottom: 2px solid #4CAF50;
        }
        header h1 { color: #4CAF50; margin-bottom: 0; }
        nav {
            background-color: #f2f2f2;
            padding: 10px 0;
            text-align: center;
            border-radius: 5px;
            margin: 20px 0;
            overflow-x: auto;
            white-space: nowrap;
        }
        nav a {
            color: #333;
            padding: 10px 15px;
            text-decoration: none;
            font-weight: bold;
            transition: background-color 0.3s, color 0.3s;
            border-radius: 5px;
            margin: 0 5px;
        }
        nav a:hover { background-color: #4CAF50; color: white; }
        .category-section { padding-top: 25px; margin-bottom: 30px; }
        .category-section h2 {
            color: #2E8B57;
            font-size: 2em;
            margin-bottom: 20px;
            border-left: 5px solid #4CAF50;
            padding-left: 15px;
        }
        .meal-item {
            background: #fafafa;
            border: 1px solid #eee;
            padding: 15px 20px;
            border-radius: 8px;
            margin-bottom: 15px;
        }
        .meal-item h3 { font-size: 1.4em; margin-top: 0; margin-bottom: 10px; color: #333; }
        .nutrition-info {
            background-color: #e9f5e9;
            border-left: 4px solid #4CAF50;
            padding: 10px 15px;
            margin-top: 10px;
            border-radius: 4px;
            font-size: 0.95em;
        }
        .nutrition-info strong { color: #2E8B57; }
        .weekly-plan table { width: 100%; border-collapse: collapse; margin-top: 15px; }
        .weekly-plan th, .weekly-plan td { border: 1px solid #ddd; padding: 12px; text-align: left; }
        .weekly-plan th { background-color: #4CAF50; color: white; }
        .weekly-plan tr:nth-child(even) { background-color: #f8f8f8; }
        footer {
            text-align: center;
            margin-top: 30px;
            padding: 20px;
            font-size: 0.9em;
            color: #777;
            border-top: 1px solid #eee;
        }
    </style>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Sarabun:wght@400;700&display=swap" rel="stylesheet">
</head>
<body>

    <div class="container">
        <header>
            <h1>🥗 รวมเมนูอาหารเพื่อสุขภาพ 🥗</h1>
            <p>เลือกแผนอาหารที่เหมาะกับเป้าหมายและไลฟ์สไตล์ของคุณ</p>
        </header>

        <nav>
            <a href="#daily">รายวัน</a>
            <a href="#weekly">รายสัปดาห์</a>
            <a href="#weightloss">ลดน้ำหนัก</a>
            <a href="#muscle">สร้างกล้ามเนื้อ</a>
            <a href="#vegan">มังสวิรัติ</a>
            <a href="#quick">ทำง่าย</a>
            <a href="#snacks">ของว่าง</a>
            <a href="#budget">สบายกระเป๋า</a>
        </nav>

        <main>
            <section id="daily" class="category-section">
                <h2>เมนูแนะนำรายวัน (ตัวอย่าง)</h2>
                <div class="meal-item">
                    <h3>🌞 มื้อเช้า: ข้าวต้มปลา</h3>
                    <p>เริ่มต้นวันใหม่อย่างสดใสด้วยเมนูที่ย่อยง่ายและให้โปรตีนสูง อิ่มสบายท้องและให้พลังงานกำลังดี</p>
                    <div class="nutrition-info">
                        <strong>สารอาหารโดยประมาณ:</strong> 280 kcal | โปรตีน 22g | ไขมัน 6g | คาร์บ 35g<br>
                        <strong>สารอาหารเด่น:</strong> โปรตีนย่อยง่ายจากเนื้อปลา, โอเมก้า 3 ช่วยบำรุงสมอง
                    </div>
                </div>
                 <div class="meal-item">
                    <h3>☀️ มื้อกลางวัน: แกงจืดเต้าหู้หมูสับ + ข้าวกล้อง 1 ทัพพี</h3>
                    <p>เมนูคลีนๆ ซดคล่องคอ ไม่หนักท้องจนเกินไป ได้โปรตีนจากเต้าหู้และหมูสับ ทานคู่กับข้าวกล้องเพื่อเพิ่มใยอาหาร</p>
                    <div class="nutrition-info">
                        <strong>สารอาหารโดยประมาณ:</strong> 350 kcal | โปรตีน 25g | ไขมัน 12g | คาร์บ 38g<br>
                        <strong>สารอาหารเด่น:</strong> โปรตีนจากพืชและสัตว์, ใยอาหารสูงจากข้าวกล้อง
                    </div>
                </div>
                <div class="meal-item">
                    <h3>🌙 มื้อเย็น: ส้มตำไทย + อกไก่ย่าง (ไม่ติดหนัง)</h3>
                    <p>มื้อเย็นเน้นโปรตีนสูงและไขมันต่ำ อกไก่ย่างช่วยให้อิ่มนาน ส่วนส้มตำช่วยเพิ่มรสชาติให้มื้ออาหารไม่น่าเบื่อ</p>
                    <div class="nutrition-info">
                        <strong>สารอาหารโดยประมาณ:</strong> 320 kcal | โปรตีน 40g | ไขมัน 8g | คาร์บ 20g<br>
                        <strong>สารอาหารเด่น:</strong> โปรตีนสูงไขมันต่ำ, วิตามินซีและไลโคปีนจากมะเขือเทศในส้มตำ
                    </div>
                </div>
            </section>

            <section id="weekly" class="category-section">
                <h2>แผนรายสัปดาห์ (ตัวอย่าง)</h2>
                <div class="weekly-plan">
                    <table>
                        <tr><th>วัน</th><th>มื้อกลางวัน</th><th>มื้อเย็น</th></tr>
                        <tr><td>จันทร์</td><td>กะเพราอกไก่ + ข้าวกล้อง</td><td>ต้มยำกุ้งน้ำใส</td></tr>
                        <tr><td>อังคาร</td><td>สุกี้น้ำ (ไม่ใส่วุ้นเส้นเยอะ)</td><td>ปลาเผา + ผักสด</td></tr>
                        <tr><td>พุธ</td><td>ข้าวผัดธัญพืชใส่ไข่</td><td>แกงเลียงกุ้งสด</td></tr>
                        <tr><td>พฤหัสบดี</td><td>ก๋วยเตี๋ยวลุยสวน</td><td>ยำวุ้นเส้น (เน้นโปรตีน)</td></tr>
                        <tr><td>ศุกร์</td><td>ลาบไก่ + ข้าวเหนียวเล็กน้อย</td><td>สลัดผักอกไก่ฉีก</td></tr>
                        <tr><td>เสาร์</td><td>เกาเหลาเลือดหมู</td><td>สเต็กปลาแซลมอน</td></tr>
                        <tr><td>อาทิตย์</td><td>เมี่ยงปลาทู</td><td>ไข่ตุ๋นหมูสับทรงเครื่อง</td></tr>
                    </table>
                </div>
            </section>
            
            <section id="weightloss" class="category-section">
                <h2>เมนูทางเลือก (เน้นลดน้ำหนัก)</h2>
                 <div class="meal-item">
                    <h3>ยำวุ้นเส้น</h3>
                    <p>เมนูยำรสจัดจ้านที่เต็มไปด้วยสมุนไพรและโปรตีนจากกุ้ง หมูสับ หรือไก่สับ ให้แคลอรี่ต่ำแต่อิ่มอร่อย</p>
                    <div class="nutrition-info">
                        <strong>สารอาหารโดยประมาณ:</strong> 250 kcal | โปรตีน 18g | ไขมัน 7g | คาร์บ 25g<br>
                        <strong>สารอาหารเด่น:</strong> สมุนไพรช่วยขับลม, เน้นโปรตีน ทำให้อิ่มนาน
                    </div>
                </div>
                 <div class="meal-item">
                    <h3>แกงส้มชะอมกุ้ง</h3>
                    <p>แกงไทยรสเปรี้ยวอมหวานที่ไม่มีส่วนผสมของกะทิ ซดร้อนๆ คล่องคอ ได้ประโยชน์จากผักและโปรตีนจากกุ้ง</p>
                    <div class="nutrition-info">
                        <strong>สารอาหารโดยประมาณ:</strong> 180 kcal | โปรตีน 15g | ไขมัน 8g | คาร์บ 10g<br>
                        <strong>สารอาหารเด่น:</strong> ใยอาหารสูงจากผัก, ไขมันต่ำเพราะไม่ใส่กะทิ
                    </div>
                </div>
            </section>

            <section id="muscle" class="category-section">
                <h2>เมนูทางเลือก (เน้นสร้างกล้ามเนื้อ)</h2>
                <div class="meal-item">
                    <h3>อกไก่ย่างพริกไทยดำ (150 กรัม)</h3>
                    <p>แหล่งโปรตีนชั้นเยี่ยมที่ปราศจากไขมัน เหมาะสำหรับทุกมื้อ โดยเฉพาะหลังออกกำลังกาย</p>
                    <div class="nutrition-info">
                        <strong>สารอาหารโดยประมาณ:</strong> 250 kcal | โปรตีน 45g | ไขมัน 5g | คาร์บ 1g<br>
                        <strong>สารอาหารเด่น:</strong> โปรตีนสูงมาก ช่วยเสริมสร้างกล้ามเนื้อ
                    </div>
                </div>
                <div class="meal-item">
                    <h3>ไข่ตุ๋นทรงเครื่อง (ใช้ไข่ 3 ฟอง)</h3>
                    <p>เมนูทำง่ายที่อุดมไปด้วยโปรตีนจากไข่และเนื้อสัตว์ (หมูสับ/ไก่สับ/กุ้ง) เนื้อเนียนนุ่ม ทานง่าย ย่อยง่าย</p>
                    <div class="nutrition-info">
                        <strong>สารอาหารโดยประมาณ:</strong> 280 kcal | โปรตีน 25g | ไขมัน 18g | คาร์บ 3g<br>
                        <strong>สารอาหารเด่น:</strong> โคลีนจากไข่แดงช่วยบำรุงสมอง, โปรตีนคุณภาพดี
                    </div>
                </div>
            </section>
            
            <section id="vegan" class="category-section">
                <h2>🥗 เมนูมังสวิรัติ / แพลนต์เบส</h2>
                <div class="meal-item">
                    <h3>ลาบเต้าหู้</h3>
                    <p>ใช้เต้าหู้ขาวแข็งบดแทนเนื้อสัตว์ ปรุงรสด้วยข้าวคั่ว มะนาว พริกป่น ได้รสชาติจัดจ้านแบบไร้เนื้อสัตว์</p>
                    <div class="nutrition-info">
                        <strong>สารอาหารโดยประมาณ:</strong> 180 kcal | โปรตีน 15g | ไขมัน 8g | คาร์บ 10g<br>
                        <strong>สารอาหารเด่น:</strong> ไอโซฟลาโวนจากถั่วเหลือง, โปรตีนจากพืช
                    </div>
                </div>
                <div class="meal-item">
                    <h3>แกงเลียงผักรวมใส่เห็ด</h3>
                    <p>ซุปร้อนๆ ที่เต็มไปด้วยใยอาหารจากผักหลากหลายชนิด เช่น บวบ ฟักทอง ใบแมงลัก และเห็ด</p>
                    <div class="nutrition-info">
                        <strong>สารอาหารโดยประมาณ:</strong> 120 kcal | โปรตีน 5g | ไขมัน 2g | คาร์บ 20g<br>
                        <strong>สารอาหารเด่น:</strong> ใยอาหารสูงมาก, วิตามินและแร่ธาตุจากผักนานาชนิด
                    </div>
                </div>
            </section>
            
            <section id="quick" class="category-section">
                <h2>⏰ เมนูทำง่าย / มื้อเร่งด่วน</h2>
                <div class="meal-item">
                    <h3>ไข่เจียวทรงเครื่อง (ใช้น้ำมันน้อย)</h3>
                    <p>เมนูสิ้นคิดที่เพิ่มคุณค่าทางอาหารได้ง่ายๆ แค่ใส่หอมใหญ่ มะเขือเทศ หรือผักอื่นๆ ที่ชอบลงไป</p>
                    <div class="nutrition-info">
                        <strong>สารอาหารโดยประมาณ:</strong> 220 kcal | โปรตีน 15g | ไขมัน 16g | คาร์บ 4g<br>
                        <strong>สารอาหารเด่น:</strong> ทำง่ายและเร็ว, เพิ่มใยอาหารจากผักที่เติม
                    </div>
                </div>
                <div class="meal-item">
                    <h3>ข้าวผัดอกไก่ (ใช้ข้าวกล้อง)</h3>
                    <p>ใช้ข้าวกล้องที่หุงเตรียมไว้ มาผัดกับอกไก่หั่นเต๋าและไข่ ปรุงรสน้อยๆ ก็อร่อยและได้สารอาหารครบ</p>
                    <div class="nutrition-info">
                        <strong>สารอาหารโดยประมาณ:</strong> 400 kcal | โปรตีน 30g | ไขมัน 10g | คาร์บ 45g<br>
                        <strong>สารอาหารเด่น:</strong> คาร์โบไฮเดรตเชิงซ้อนจากข้าวกล้อง, โปรตีนสูง
                    </div>
                </div>
            </section>

            <section id="snacks" class="category-section">
                <h2>🍎 ของว่างเพื่อสุขภาพ</h2>
                <div class="meal-item">
                    <h3>โยเกิร์ตกรีกกับผลไม้สด (1 ถ้วย)</h3>
                    <p>โปรตีนสูงจากโยเกิร์ต ช่วยให้อิ่มนาน ทานคู่กับผลไม้ที่ชอบ เช่น เบอร์รี่ หรือกล้วย เพื่อเพิ่มวิตามิน</p>
                    <div class="nutrition-info">
                        <strong>สารอาหารโดยประมาณ:</strong> 180 kcal | โปรตีน 20g | ไขมัน 2g | คาร์บ 20g<br>
                        <strong>สารอาหารเด่น:</strong> โปรไบโอติกส์ช่วยเรื่องลำไส้, โปรตีนสูงทำให้อิ่ม
                    </div>
                </div>
                <div class="meal-item">
                    <h3>ถั่วแอลมอนด์อบ (1 กำมือ หรือ ~28 กรัม)</h3>
                    <p>เป็นของว่างที่เคี้ยวเพลินและมีประโยชน์ ให้ไขมันดี โปรตีน และใยอาหาร แต่ควรจำกัดปริมาณ</p>
                    <div class="nutrition-info">
                        <strong>สารอาหารโดยประมาณ:</strong> 165 kcal | โปรตีน 6g | ไขมัน 14g | คาร์บ 6g<br>
                        <strong>สารอาหารเด่น:</strong> ไขมันดี (Monounsaturated), วิตามินอี, แมกนีเซียม
                    </div>
                </div>
            </section>
            
            <section id="budget" class="category-section">
                <h2>💰 เมนูสุขภาพสบายกระเป๋า</h2>
                <div class="meal-item">
                    <h3>ผัดถั่วงอกใส่เต้าหู้</h3>
                    <p>ถั่วงอกและเต้าหู้เป็นวัตถุดิบโปรตีนสูงที่ราคาถูกมาก ผัดง่ายๆ ปรุงรสด้วยซีอิ๊วเล็กน้อยก็อร่อยแล้ว</p>
                    <div class="nutrition-info">
                        <strong>สารอาหารโดยประมาณ:</strong> 200 kcal | โปรตีน 16g | ไขมัน 10g | คาร์บ 8g<br>
                        <strong>สารอาหารเด่น:</strong> ราคาประหยัด, วิตามินเคจากถั่วงอก
                    </div>
                </div>
                <div class="meal-item">
                    <h3>ต้มจืดไข่น้ำ</h3>
                    <p>เมนูซุปทำง่าย ใช้วัตถุดิบน้อย มีแค่ไข่ไก่ หมูสับเล็กน้อย และผักชีต้นหอม เหมาะสำหรับวันเบาๆ</p>
                    <div class="nutrition-info">
                        <strong>สารอาหารโดยประมาณ:</strong> 150 kcal | โปรตีน 12g | ไขมัน 9g | คาร์บ 2g<br>
                        <strong>สารอาหารเด่น:</strong> คล่องคอ ย่อยง่าย, ใช้งบประมาณน้อย
                    </div>
                </div>
            </section>

        </main>

        <footer>
            <p>**หมายเหตุ:** ปริมาณแคลอรี่และสารอาหารเป็นเพียงค่าประมาณ อาจเปลี่ยนแปลงได้ตามวัตถุดิบและปริมาณที่ใช้</p>
            <p>ดูแลสุขภาพและเลือกทานอาหารที่มีประโยชน์นะคะ ❤️</p>
        </footer>
    </div>
</body>
</html>
