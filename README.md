<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Agrawal Family Tree</title>
<style>
  body {
    font-family: Arial, sans-serif;
    margin: 20px;
    background: #f9f9f9;
    color: #333;
  }
  h1 {
    text-align: center;
    margin-bottom: 30px;
  }
  .tree ul {
    list-style-type: none;
    padding-left: 20px;
  }
  .tree li {
    margin: 5px 0;
    cursor: pointer;
    position: relative;
  }
  .tree li::before {
    content: "";
    position: absolute;
    top: 12px;
    left: -15px;
    border-left: 1px solid #ccc;
    border-bottom: 1px solid #ccc;
    width: 15px;
    height: 15px;
  }
  .tree li::after {
    position: absolute;
    content: "";
    top: 27px;
    left: -15px;
    border-left: 1px solid #ccc;
    height: 100%;
  }
  .tree li:last-child::after {
    display: none;
  }
  .tree li > span {
    padding: 3px 8px;
    border-radius: 4px;
  }
  .tree li > span:hover {
    background-color: #e0e0e0;
  }
  .nested {
    display: none;
  }
  .active {
    display: block;
  }
  .toggle::before {
    content: "▶";
    display: inline-block;
    margin-right: 6px;
    transform: rotate(0deg);
    transition: transform 0.2s ease;
  }
  .toggle.active::before {
    transform: rotate(90deg);
  }
  .person {
    font-weight: bold;
  }
  .spouse {
    font-style: italic;
    color: #555;
  }
</style>
</head>
<body>

<h1>Agrawal Family Tree</h1>

<div class="tree">
  <ul>
    <li><span class="toggle person">KaluRam Agrawal ji (3× Great Grand Grandfather)</span>
      <ul class="nested">
        <li><span class="person">Binj Raj Agrawal ji (Great Great Grand Grandfather)</span></li>
        <li><span class="person">Ram Kumar Agrawal ji (Brother Great Great Grand Grandfather)</span></li>
        <li><span class="toggle person">Shrinarayan Agrawal ji (Great Grand Grandfather) (SN Family)</span>
          <ul class="nested">
            <li><span class="spouse">Laxmi Devi Agrawal</span></li>
            <li><span class="toggle person">Ram Kisan Agrawal ji (R N) (Great Grandfather) (Bilaspur, Raipur)</span>
              <ul class="nested">
                <li><span class="spouse">Birdi Bai Agrawal</span></li>
                <li><span class="toggle person">Ram Dayal Agrawal ji (Bilaspur)</span>
                  <ul class="nested">
                    <li><span class="spouse">Anguri Devi Agrawal</span></li>
                    <li><span class="toggle person">Govardhan Agrawal ji (Tauji)</span>
                      <ul class="nested">
                        <li><span class="spouse">Lalita Agrawal</span></li>
                        <li>Komal Agrawal (married to Hari Shankar Ag.)</li>
                        <li>Ayush Agrawal</li>
                        <li>Payal Agrawal (married to Ram Krishna Shaoo - Happy Shaoo)</li>
                      </ul>
                    </li>
                    <li><span class="toggle person">Manish Kumar Agrawal ji (Papa)</span>
                      <ul class="nested">
                        <li><span class="spouse">Nidhi Agrawal</span></li>
                        <li>Aaditya Agrawal</li>
                        <li>Pratham (Naman) Agrawal</li>
                      </ul>
                    </li>
                  </ul>
                </li>
                <li><span class="toggle person">Om Prakash Agrawal ji (Bilaspur)</span>
                  <ul class="nested">
                    <li><span class="spouse">Nirmala Devi Agrawal</span></li>
                    <li><span class="toggle person">Kamlesh Agrawal ji (Tauji)</span>
                      <ul class="nested">
                        <li><span class="spouse">Pinki Agrawal</span></li>
                        <li>Harsh (Keshu) Agrawal (married to Khushboo Dua)</li>
                        <li>Pulkit (Chuchu) Agrawal</li>
                      </ul>
                    </li>
                    <li><span class="toggle person">Vimlesh Agrawal ji (Tauji)</span>
                      <ul class="nested">
                        <li><span class="spouse">Rekha Agrawal</span></li>
                        <li>Nikunj Agrawal</li>
                        <li>Aditi Agrawal</li>
                      </ul>
                    </li>
                    <li><span class="toggle person">Bunty Agrawal ji (Tauji)</span>
                      <ul class="nested">
                        <li><span class="spouse">Shikha Agrawal</span></li>
                        <li>Kshitij Agrawal</li>
                      </ul>
                    </li>
                  </ul>
                </li>
                <li><span class="toggle person">Nand Kishore Agrawal ji (Raipur)</span>
                  <ul class="nested">
                    <li><span class="spouse">Sushila Devi Agrawal</span></li>
                    <li><span class="toggle person">Ajay Agrawal ji (Tauji)</span>
                      <ul class="nested">
                        <li><span class="spouse">Aarti Agrawal</span></li>
                        <li>Tanisha Agrawal</li>
                      </ul>
                    </li>
                    <li><span class="toggle person">Pintu Agrawal ji (Chacha)</span>
                      <ul class="nested">
                        <li><span class="spouse">Sweta Agrawal</span></li>
                        <li>Tejas Agrawal</li>
                        <li>(Gudia) Agrawal</li>
                      </ul>
                    </li>
                  </ul>
                </li>
              </ul>
            </li>
            <li><span class="toggle person">Gajanan Agrawal ji (G A) (Great Grandfather) (Bilaspur, Bilha, Baki Mogra, Raipur, Korba)</span>
              <ul class="nested">
                <li><span class="spouse">Shanti Devi Agrawal</span></li>
                <li><span class="toggle person">Shyam Shundar Agrawal ji (Bilaspur)</span>
                  <ul class="nested">
                    <li><span class="toggle person">Satish (Rama) Agrawal ji (Tauji)</span>
                      <ul class="nested">
                        <li><span class="spouse">Khushboo Agrawal</span></li>
                        <li>Krishna Agrawal</li>
                        <li>Radhe Agrawal</li>
                      </ul>
                    </li>
                  </ul>
                </li>
                <li><span class="toggle person">Ratan lal Agrawal ji (Korba)</span>
                  <ul class="nested">
                    <li><span class="toggle person">Arun Agrawal (Tauji)</span>
                      <ul class="nested">
                        <li><span class="spouse">Saroj Agrawal</span></li>
                        <li>Aditya (Adi) Agrawal</li>
                        <li>Aditi (Siwa) Agrawal</li>
                      </ul>
                    </li>
                    <li><span class="toggle person">Dhiraj Agrawal (Tauji)</span>
                      <ul class="nested">
                        <li><span class="spouse">Shaily Agrawal</span></li>
                        <li>Siddhi Agrawal</li>
                        <li>Siddhant Agrawal</li>
                      </ul>
                    </li>
                  </ul>
                </li>
                <li><span class="toggle person">Makhan lal Agrawal ji (Bilaspur, Bilha)</span>
                  <ul class="nested">
                    <li><span class="toggle person">Mukesh Agrawal ji (Chacha)</span>
                      <ul class="nested">
                        <li><span class="spouse">Varsha Agrawal</span></li>
                        <li>Eshana (Khushi) Agrawal</li>
                        <li>Aarna (Kuhoo) Agrawal</li>
                      </ul>
                    </li>
                    <li><span class="toggle person">Rupesh (Chotu) Agrawal ji (Chacha)</span>
                      <ul class="nested">
                        <li><span class="spouse">Jyoti Agrawal</span></li>
                        <li>Diya Agrawal</li>
                      </ul>
                    </li>
                  </ul>
                </li>
                <li><span class="toggle person">Ram Swaroop Agrawal ji (Raipur)</span>
                  <ul class="nested">
                    <li><span class="toggle person">Amit Agrawal ji</span>
                      <ul class="nested">
                        <li><span class="spouse">Amrita Agrawal</span></li>
                        <li>Aarav (Ishu) Agrawal</li>
                        <li>Vedant Agrawal</li>
                      </ul>
                    </li>
                    <li><span class="toggle person">Sumit Agrawal ji</span></li>
                  </ul>
                </li>
                <li><span class="toggle person">Babli (Bal Mukund) Agrawal ji (BakiM.)</span>
                  <ul class="nested">
                    <li><span class="toggle person">Praful Agrawal (Tauji)</span>
                      <ul class="nested">
                        <li><span class="spouse">Renu Agrawal</span></li>
                        <li>Kanika Agrawal (Mandolia)</li>
                        <li>Anshika Agrawal (Mandolia)</li>
                        <li>Archit Agrawal (Mandolia)</li>
                      </ul>
                    </li>
                    <li><span class="toggle person">Pramod Agrawal</span>
                      <ul class="nested">
                        <li><span class="spouse">Manisha Agrawal</span></li>
                        <li>Aanya Agrawal</li>
                        <li>Arohi Agrawal</li>
                        <li>Misti Agrawal</li>
                      </ul>
                    </li>
                    <li><span class="toggle person">Prakash (Kaku) Agrawal</span>
                      <ul class="nested">
                        <li><span class="spouse">Juhi Agrawal</span></li>
                        <li>Vivan Agrawal</li>
                        <li>Reyan Agrawal</li>
                      </ul>
                    </li>
                  </ul>
                </li>
                <li><span class="toggle person">Suresh Agrawal ji (Bilha)</span>
                  <ul class="nested">
                    <li><span class="toggle person">Saurabh (Kannu) Agrawal ji</span>
                      <ul class="nested">
                        <li><span class="spouse">Neha Agrawal</span></li>
                        <li>Kashvi Agrawal</li>
                        <li>Krishvi Agrawal</li>
                      </ul>
                    </li>
                  </ul>
                </li>
              </ul>
            </li>
            <li><span class="toggle person">Ram Gopal Agrawal ji (Great Grandfather) (Bagbahara)</span>
              <ul class="nested">
                <li><span class="spouse">Laxmi Devi Agrawal</span></li>
                <li><span class="toggle person">Sita Ram Agrawal ji (Bagbahara)</span>
                  <ul class="nested">
                    <li><span class="spouse">Rukhmani Devi Agrawal</span></li>
                    <li><span class="toggle person">Rishi (Tillu) Agrawal ji (Tauji)</span>
                      <ul class="nested">
                        <li><span class="spouse">Susma (Dolly) Agrawal</span></li>
                        <li>Subhi Agrawal</li>
                        <li>Kunal Agrawal</li>
                      </ul>
                    </li>
                    <li><span class="toggle person">Dheeraj (Vicky) Agrawal ji</span>
                      <ul class="nested">
                        <li><span class="spouse">(Chanchal) to Agrawal</span></li>
                        <li>Aditya Agrawal</li>
                        <li>Udit Agrawal</li>
                      </ul>
                    </li>
                  </ul>
                </li>
                <li><span class="toggle person">Radhe Shyam Agrawal ji (Bagbahara)</span>
                  <ul class="nested">
                    <li><span class="spouse">Kanta Devi Agrawal</span></li>
                    <li><span class="toggle person">Rajesh (Ashu) Agrawal ji</span>
                      <ul class="nested">
                        <li><span class="spouse">Megha Agrawal</span></li>
                        <li>Laxita (Nishu) Agrawal</li>
                        <li>Shreyanshi (Kuhu) Agrawal</li>
                        <li>Preksha Agrawal</li>
                      </ul>
                    </li>
                    <li><span class="toggle person">Rupesh (Goldy) Agrawal ji (Chacha)</span>
                      <ul class="nested">
                        <li><span class="spouse">Ekta Agrawal</span></li>
                        <li>Ekagra Agrawal</li>
                        <li>Rupanshi Agrawal</li>
                      </ul>
                    </li>
                  </ul>
                </li>
                <li><span class="toggle person">Murari Lal Agrawal ji (Bagbahara)</span>
                  <ul class="nested">
                    <li><span class="spouse">Kanta Agrawal</span></li>
                    <li><span class="toggle person">Abhishek (Minku) Agrawal ji</span>
                      <ul class="nested">
                        <li><span class="spouse">Tripti Agrawal</span></li>
                        <li>Aarav Agrawal</li>
                        <li>Yashi Agrawal</li>
                      </ul>
                    </li>
                    <li><span class="toggle person">Anurag (Pampu) Agrawal ji</span>
                      <ul class="nested">
                        <li><span class="spouse">Sapna Agrawal</span></li>
                        <li>Vidhi Agrawal</li>
                        <li>Siya Agrawal</li>
                        <li>Shivanshi Agrawal</li>
                      </ul>
                    </li>
                    <li><span class="toggle person">Abhishar (Sonu) Agrawal ji</span>
                      <ul class="nested">
                        <li><span class="spouse">Madhu Agrawal</span></li>
                        <li>Ayansh Agrawal</li>
                        <li>Aarika Agrawal</li>
                      </ul>
                    </li>
                  </ul>
                </li>
                <li><span class="toggle person">Lal Chand (Lallu) Agrawal ji (Bagbahara)</span>
                  <ul class="nested">
                    <li><span class="spouse">Durgi Agrawal</span></li>
                    <li><span class="toggle person">Deepak (Kanha) Agrawal ji</span>
                      <ul class="nested">
                        <li><span class="spouse">Rashi (Khushboo) Agrawal</span></li>
                        <li>Aadhya Agrawal</li>
                      </ul>
                    </li>
                  </ul>
                </li>
                <li><span class="toggle person">Anil Agrawal ji (Bagbahara)</span>
                  <ul class="nested">
                    <li><span class="spouse">Sushma Agrawal</span></li>
                    <li><span class="toggle person">Shivang Agrawal</span>
                      <ul class="nested">
                        <li><span class="spouse">Jyoti Agrawal</span></li>
                        <li>Divyesh Agrawal</li>
                      </ul>
                    </li>
                    <li><span class="toggle person">Narayan Agrawal</span>
                      <ul class="nested">
                        <li>Unmarried</li>
                      </ul>
                    </li>
                  </ul>
                </li>
              </ul>
            </li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</div>

<script>
  // Toggle nested lists on click
  document.querySelectorAll('.toggle').forEach(function(toggler) {
    toggler.addEventListener('click', function(e) {
      e.stopPropagation();
      this.classList.toggle('active');
      const nested = this.nextElementSibling;
      if (nested) {
        nested.classList.toggle('active');
      }
    });
  });
</script>

</body>
</html>
