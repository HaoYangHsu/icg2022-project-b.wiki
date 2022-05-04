# Welcome to the icg2022-project-b wiki!

This is where we will explain what we have developed for the crane simulator.

## Controls: 

<img width="699" alt="截圖 2022-05-04 下午11 33 56" src="https://user-images.githubusercontent.com/101795156/166717785-25052f34-219c-4df9-898f-415305e41697.png">

The tower crane is assembled by a tower mast, a rib, a trolly, and a hook. The hierarchy of these components is showed in the below figure. The tower mast is supposed not to be moved during a game.

![image](https://user-images.githubusercontent.com/101795156/166716717-ded92aa3-faf9-4958-9a9a-e7bd76cfcbdb.png)

The tower-crane gameobject contain a script named TowerCrane, which include main controlling commands. We start with controls of the rib and trolly. 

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

## Functions:
## UI: