For Increment 2, we completed the tasks we set out to complete. In this iteration, we had taken a lot of information about API’s and AR engines that we are going to use. We completed the following tasks:

* 	Recognizing the simple mathematical Expressions.
* 	Evaluating those expressions and Displaying the result.
*       Recording everything which was scanned and evaluated and saving it in the history.


Implementation, Description and Deployment:

Library / API used : Core Math Img Proc 
[ Optical Character Recognition ]

	Module 1: Prototypes
 
		- contains an image dataset of all possible math symbols & alphabets

	Module 2: Math Recog 

		- Image Chop

		- Expression Recognizer

			* 1. cut horizontally;

			 * 2. cut vertically;

			 * 3. recognize characters that can be recognized;

			 * 4. extract to recognize

			 * 5. disconnect to recognize.

		- CharLearningMgr

		- Unit Recognizer

	Module 3: DataSet Loader

**OUTPUT :**

![](https://github.com/sreeram843/ASE_Final_Project-SP2018/blob/master/Documentation/r4.jpeg)

![](https://github.com/sreeram843/ASE_Final_Project-SP2018/blob/master/Documentation/r3.jpeg)

![](https://github.com/sreeram843/ASE_Final_Project-SP2018/blob/master/Documentation/r1.jpeg)

![](https://github.com/sreeram843/ASE_Final_Project-SP2018/blob/master/Documentation/r2.jpeg)

**Sample code **

 Sample code:
i. Preprocess:

 
BufferedImage image = ImageMgr.readImg(strSrcFolder + File.separator + strImageFile);

byte[][] biMatrix = ImageMgr.convertImg2BiMatrix(image);



ii. RecognizeMathExpr

BufferedImage image = ImageMgr.readImg(strImageFile);
byte[][] biMatrix = ImageMgr.convertImg2BiMatrix(image);
ImageChop imgChop = new ImageChop();
imgChop.setImageChop(biMatrix, 0, 0, biMatrix.length, biMatrix[0].length, ImageChop.TYPE_UNKNOWN);
imgChop = imgChop.convert2MinContainer();
System.out.println("Now reading image file " + strImageFile + " :");
String strOutput = "\\Exception";
            StructExprRecog ser = ExprRecognizer.recognize(imgChop, null, -1, 0, 0);
            StructExprRecog serOld = ser;
            if (ser != null) {
                ser = ser.restruct();
                serOld = ser;
                if (ser != null) {
                    ser.rectifyMisRecogChars1stRnd(clm);
                    ser.rectifyMisRecogChars2ndRnd();
                    ser.rectifyMisRecogWords(mwm);
                    SerMFPTransFlags smtFlags = new SerMFPTransFlags();
                    smtFlags.mbConvertAssign2Eq = true;
                    strOutput = SerMFPTranslator.cvtSer2MFPExpr(ser, null, new CurPos(0), mwm, smtFlags);
                } 
            } 
       } 
System.out.println("After restruct, image " + strImageFile + " includes expression :\n" + strOutput);
