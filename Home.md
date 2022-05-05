# Welcome to the icg2022-project-b wiki!

This is where we will explain what we have developed for the crane simulator.
This crane simulator will have you working on a harbor to sort out the containers from the ship and safely unload them to solid land.

## Controls: 

<img width="699" alt="截圖 2022-05-04 下午11 33 56" src="https://user-images.githubusercontent.com/101795156/166717785-25052f34-219c-4df9-898f-415305e41697.png">

The tower crane is assembled by a tower mast, a jib, a trolly, and a hook. The hierarchy of these components is showed in the below figure. The tower mast is supposed not to be moved during a game.

![image](https://user-images.githubusercontent.com/101795156/166716717-ded92aa3-faf9-4958-9a9a-e7bd76cfcbdb.png)

The tower-crane gameobject contain a script named TowerCrane, which includes main controlling commands. We start with controls of the jib and trolly. 

    void Update()
    {
        if (Input.GetKey(KeyCode.LeftArrow))
        {
            m_Jib.transform.Rotate(0, 0, -ROTATION_SPEED * Time.deltaTime);
        }
        else if (Input.GetKey(KeyCode.RightArrow))
        {
            m_Jib.transform.Rotate(0, 0, +ROTATION_SPEED * Time.deltaTime);
        }
        if (Input.GetKey(KeyCode.UpArrow) && m_Trolley.transform.localPosition.y > -16f)
        {
            m_Trolley.transform.Translate(0, -MOVE_SPEED * Time.deltaTime, 0);
        }
        else if (Input.GetKey(KeyCode.DownArrow) && m_Trolley.transform.localPosition.y < 0f)
        {
            m_Trolley.transform.Translate(0, MOVE_SPEED * Time.deltaTime, 0);

When the key **LeftArrow** or **RightArrow** is pressed, the jib will rotate. The center of the jib is set to be the connection point with the tower mast. As the trolly being a child gameobject of the jib, it will move with the jib. There is no limit of the degree of rotation, and the angular velocity is a constant (3.0).  

The translation of the trolly is similar to the jib's rotation, and controlled by the keys **UpArrow** and **DownArrow**. To keep the trolly on the jib, it will ensure that the position of trolly is within the limit.

To make the crane look more physical, the movement of the hook isn't the direct result of these key controls, but using a configurable joint between it and the trolly. As the gravity of the hook is turned on, it will automatically be translated and oscillate below the trolly when the trolly is moved. Because the center of mass of the hook by default isn't ideal, the initial position of the hook needs some fine tuning so that it will not tilt unnaturally. The joint's linear damping of each direction is set to be 30.0, so that oscillation of the hook isn't annoying.  

For the lifting and lowering of the hook, we use two keys **Q** and **E** to control.

        if (Input.GetKey(KeyCode.Q))
        {
            var limit = m_Joint.linearLimit;
            if (limit.limit >= 1f)
            {
                limit.limit -= CRANE_SOEED * Time.deltaTime;
                m_Joint.linearLimit = limit;
            }
        }
        else if (Input.GetKey(KeyCode.E))
        {
            var limit = m_Joint.linearLimit;
            if (limit.limit <= 20f)
            {
                limit.limit += CRANE_SOEED * Time.deltaTime;
                m_Joint.linearLimit = limit;
            }
        }

        UpdateCable();

We modify the linear limit of the joint to change the hook's height. There is a limitation of the length of the joint. The function `UpdateCable` updates line renderer of the cable.

The way for the hook to attach objects is similar to one in the lab 3D Physics. The only modification is that attaching and detaching process is repeatable. When an object is detached, the below code will be executed, which shows that prior to be set as `null`, `m_JointForObject` and `m_DetectedObject` will be reset to the state before attaching.

            GameObject.Destroy(m_JointForObject);
            m_JointForObject = null;
            m_DetectedObject.material.color = Color.white;
            m_DetectedObject = null; 
### Noise

The Containers will make noises when they collide with other objects.

    public class Container : MonoBehaviour
    {
        public AudioSource bang;
        [SerializeField] public bool inside = false;
        [SerializeField] public Text numtxt;
        [SerializeField] public int innum ;

        public Count script;

    


    // Start is called before the first frame update
    void Start()
    {
        
        bang = GetComponent<AudioSource>();
        //Loadtext ts = GetComponent<Loadtext>();
    }

    void OnCollisionEnter (Collision other) {

        bang.Play();
    }


## Cameras:

There are two main cameras, a free camera and a fixed camera. The free camera can translate and rotate in any direction. The fixed camera is placed at the location of the control room, whose view is shown in the below figure.  

![image](https://user-images.githubusercontent.com/101795156/166747009-40a6cb0f-70b3-4a56-8079-26cafdb219f1.png)

Because the fixed camera is a child object of the jib, the horizontal movement is fixed with the jib; The vertical movement is controlled by user's mouse. The above left and right figures are the results of this control. 

Besides these main cameras, there is also a hook camera fixed on the hook, whose scene is always displayed in the right bottom corner. We can judge the distance between the hook and the target object through this camera.


## UI:
![image](https://user-images.githubusercontent.com/102281396/166864897-cf69c27b-4643-459a-a1f9-0a2a6c0285c8.png)


Includes a Timer that can be set up for the time limit, a Maximum height analyzer, and an extra camera to see where the Hook is going. Also checks how many containers are on land and Scores the player based on time,stacks, and number of containers.


### Height detector

```
public class Stackdetect : MonoBehaviour
{
    [SerializeField] GameObject[] contentity = new GameObject[11];
    [SerializeField] private Text hitxt;
    [SerializeField] private Text numtxt;
    float[] A = new float [11];
    public int sum = 0;
    


    public float defaultheight = 0;
    // Start is called before the first frame update
    void Start()
    {
      
    }

    // Update is called once per frame
    void Update()
    {
      
       
         detectheight(); 
     }
    void detectheight()
    {
        for (int i = 0; i < 11; i++)
        { A[i] = contentity[i].transform.position.y; }

         defaultheight = A.Max();

        hitxt.text = defaultheight.ToString();
           

        

    }
}
```

### Count number of unloaded objects

```
public class Count: MonoBehaviour
{
    public int unload = 0;
    
    [SerializeField] private Text numtxt;
    [SerializeField]  bool inside = false;
    // Start is called before the first frame update
    void Start()
    {
        
    }

    private void OnTriggerEnter(Collider collision)
    {
        if (collision.gameObject.tag == "block")
        {
            inside = true;
            unload++; }
    }

    private void OnTriggerExit(Collider other)
    {
        if (other.gameObject.tag == "block")
        {
            inside = false;
            unload--; }
    }

    // Update is called once per frame
    void Update()
    {
      numtxt.text = "Unloaded : " + unload.ToString();
    }
}
```

### Scoring system + button

```
public class Score : MonoBehaviour
{
    [SerializeField] private Text scoretxt;
    public Stackdetect stack;
    public Timer timeremaining;
    public Count unloaded;
    float points;
    // Start is called before the first frame update
    void Start()
    {
        
    }
    public void print()
    {
        Debug.Log(" You scored "+ points.ToString()+ " Nice! ");
        UnityEditor.EditorApplication.isPlaying = false;
    }
    // Update is called once per frame
    void Update()
    {

        points = (stack.defaultheight * 100) + (timeremaining.time) + (unloaded.unload*100);
        scoretxt.text =" Score : " + points.ToString();

    }
}
```

### Timer Script

```
public class Timer: MonoBehaviour
{
    [SerializeField] public float time = 600;
    [SerializeField] private Text timetxt;
    // Start is called before the first frame update
    void Start()
    {

    }

    // Update is called once per frame
    void Update()
    {
        if (time > 0)
        {
            time -= Time.deltaTime;
            timetxt.text = time.ToString();
        }
        else
        {
            Debug.Log("Time's Up!");
            UnityEditor.EditorApplication.isPlaying = false;

        }
    }
}
```