 console.log(openOrSenior([[18, 20], [45, 2], [55, -1], [37, 6], [21, 21], [78, 9]]));

        function openOrSenior(data) {
            console.log(data[1]);
            console.log(data.length);
            let arrAnswers = [];
            //loop through the array of data to ask questions
         {
                // is the age greater than 54
                if (data[i][0] > 54) {
                    if (data[i][1] > 7) {

                        arrAnswers[i] = "Senior";
                    } else {
                        arrAnswers[i] = "Open";
                    }

                } else {
                    arrAnswers[i] = "Open";
                }
            }
            return arrAnswers;
            // is the handicap greater than 7
        }