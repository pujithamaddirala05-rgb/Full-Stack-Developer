<!DOCTYPE html>
<html>
<head>
    <title>RCB Players - Bootstrap</title>

    <!-- Bootstrap CSS only -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>

<div class="container mt-4">

    <!-- Heading -->
    <h3 class="text-center">RCB Players</h3>
    <p class="text-center">Bootstrap Grid and Flex Example</p>

    <!-- GRID SYSTEM -->
    <h5 class="mt-4">Grid System</h5>

    <div class="row text-center">
        <div class="col-12 col-md-4 border p-2">
            <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSHkz-CtfvMGgRgdHNQsxEMfsV37rycmXyYn4jbyBlVnEZZ-edxrgDlTl1Rbfo6teEkc2zsRuzlDUSc71RWUp5JtoegBcvnZPuUMwRmkDw&s=10"
                 class="img-fluid" alt="Virat Kohli">
            <p>Virat Kohli</p>
        </div>

        <div class="col-12 col-md-4 border p-2">
            <img src="https://img1.hscicdn.com/image/upload/f_auto/lsci/db/PICTURES/CMS/320000/320068.6.jpg"
                 class="img-fluid" alt="padikkal">
            <p>padikkal</p>
        </div>

        <div class="col-12 col-md-4 border p-2">
            <img src="https://images.financialexpressdigital.com/2018/04/IPL-2018-9.jpg?quality=100"
                 class="img-fluid" alt="ABD">
            <p>ABD</p>
        </div>

        <div class="col-12 col-md-4 border p-2">
            <img src="https://media.crictracker.com/media/attachments/1685394467279_Glenn-Maxwell.jpeg"
                 class="img-fluid" alt="Glenn Maxwell">
            <p>Glenn Maxwell</p>
        </div>
    </div>

    <!-- FLEX SYSTEM -->
    <h5 class="mt-4">Flexbox</h5>

    <div class="d-flex flex-column flex-md-row border p-2 text-center">
        <div class="p-2 border">RCB</div>
        <div class="p-2 border">IPL Team</div>
        <div class="p-2 border">Bangalore</div>
    </div>

    <!-- Footer -->
    <div class="text-center mt-4">
        <p>Created using Bootstrap</p>
    </div>

</div>

</body>
</html>

<!DOCTYPE html>
<html>
<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial;
}

.header {
  text-align: center;
  padding: 32px;
}

.row {
  display: -ms-flexbox; /* IE10 */
  display: flex;
  -ms-flex-wrap: wrap; /* IE10 */
  flex-wrap: wrap;
  padding: 0 4px;
}

/* Create four equal columns that sits next to each other */
.column {
  -ms-flex: 25%; /* IE10 */
  flex: 25%;
  max-width: 25%;
  padding: 0 4px;
}

.column img {
  margin-top: 8px;
  vertical-align: middle;
  width: 100%;
}

/* Responsive layout - makes a two column-layout instead of four columns */
@media screen and (max-width: 800px) {
  .column {
    -ms-flex: 50%;
    flex: 50%;
    max-width: 50%;
  }
}

/* Responsive layout - makes the two columns stack on top of each other instead of next to each other */
@media screen and (max-width: 600px) {
  .column {
    -ms-flex: 100%;
    flex: 100%;
    max-width: 100%;
  }
}
</style>
</body>
</html>
