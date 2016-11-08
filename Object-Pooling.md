Object Pooling example

    using com.dreamwagon.axe;

    //Declare your object pool
    public Pool<MyObject> myObjectPool = new Pool<MyObject>(new MyObject[128], CreateMyObject);

    //Factory method to instantiate object. Will be called only to initialize objects in the pool.
    public static MyObject CreateMyObject()
    {
      return new MyObject();
    }

    //Example implementation of allocation
    MyObject myObj = myObjectPool.alloc();
    myObj.position.X = Position.X;
    myObj.position.Y = Position.Y;
    myObj.Init(); //Reset values from last use etc
    myObjectsInGameList.Add(myObj);


    //Example implementation free pool objects
    private void UpdateMyObject()
    {
       foreach (MyObject sm in myObjectsInGameList)
       {
          sm.Update();
          if (sm.IsCompleted())
          {
              myObjectPool.free(sm);
          }
        }
        //Maintain a list of items to be removed from myObjectsInGameList and remove them too if needed
    }
