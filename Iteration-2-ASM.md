# **Add Some Meat**

In this iteration we will be finish the functionality of the basic state, mean we going to send to cloud min' data package of "pulse" every X time.
the sensor will send a package that says "everything is ok", for us it mean there was no change to data, as well as the sensor is function. 


### Iteration Goals



### Iteration Roles
Itamar:
* building the system "skeleton" 


Ori:
* see how active python on IoT device

## Issue Management
[Issue Management Board](https://github.com/itamargs/Iot_Project/milestones)


# **Iteration Result:**

**Skeleton**

class device(ABC):

    def __init__(self, interval, ID, description):
        self.interval = interval
        self.ID = 12
        self.description = description
        self.dataType = "my data type"
        self.mode = "standBy"  #device state: standby= regular mode (waiting for something to happen)
        print("device: init device:", description)

    def save(self, path):
        with open(path, 'wb') as f:
            return pickle.dump(self, f)

    def load(self, path):
        with open(path, 'rb') as f:
            self.__dict__.update(pickle.load(f).__dict__)

    @abstractmethod
    # override from device
    def setInterval(self, interval):  # interval for heart beat send
        pass


    #override from device
    def doesNeedAnalyzing(self):   # is the data need to be analyzed (example: if only 1 second past from last time there is no need)
        print("device: check if need analyze")
        return True  # todo: just place holder, need to check if need analyze

    @abstractmethod
    # override from device
    def deleteOutdatedData(self):  # delete data who isn't nececcery anymore for cleaning space in device memory
        print("device: deleteOutdatedData")
        pass

    #todo: ERASE?
    # def sendData(self):  # send data to cloud
    #     print("device: sending data")
    #     pass

    def getReady(self):  # final initializaion of device
         pass

    def isTheDataHasChanged(self):  # boolean
          pass

    def getChange(self):  # get the change from the old data that captured in sensor to the new data captured
         pass

    def sendPulse(self):  # pulse heart beat to the server
        print("device: sending pulse")
        pass

    def isReady(self, false):  # is the device ready to send data amd etc?
        pass

    def createData(self, dataType):  # create the data file
        pass

    def setDescription(self, description):  # set a new (textual) description to the device
        pass

    def deleteOutDatedData(self):
        pass  # todo: place holder. need to write the method



    def printDetails(self):
        pass

    def sendData(self, path):
        pass

**IoT Devloper Guide**
[Devloper Guid for IoT Device](https://s3-ap-southeast-1.amazonaws.com/mediatek-labs-imgs/downloads/c9174962c0a4b65fe4a2d70f6c691937.pdf?response-content-disposition=inline%3B%20filename%3DMediaTek_LinkIt_Smart_7688_Developers_Guide_V1_1.pdf&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Security-Token=FQoDYXdzEFgaDPG8I%2F8kyEBgER%2BWtSKmA4tVoaZPky9Zi%2BPTViLN4FWhwJfO1W3PIrwCFkS7PERGOh3vMWQatlVEOaKrYpmQPeShbEcsxTtIG%2BuQYOqczYFtFQh2de9gvhfzAzKOikuXIT5oauLG6yQmqIEHV7Utg0Iu4oGGapLoa3YvWCUZW9Rqt0mkAinhdL05B2NnVYAm%2Bu%2FOThWg7IIqACke6QNXBv8670s23GBMM6eXHFgHGbR5zDYLwxk0XDHp4RjFwiiDKW2%2BN644BeFIs7HYZXXwUajkgpqz%2Bdyesl0Fc87i%2F6Dug9HyJwEQhZ0YUx9NsXylhEYCTqSoHVsrwiofw9S5RgYKeXWNW%2Fa1eILiFvCi1v0UDx3EctnUb0YQWgpry5MbJd6rJFS8pW4XXBll7bWQvYrYr7j4cjBCp0TpwxAIpsbmghgVVpiMrd4UujjO5BVpXZTrPmp2vB%2BEANwZCzAXc9kfrPcmeeJ3fyhgBXuGahqONAeUIp5UZ5hFGEHTYvwStafX1krEkEHLvSGZ9EO7CQM44c8vBI4XJIRoBZ8eON1IxptuaXFjtScTxbCuIgixeh%2Frk2PpKPyhztgF&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=ASIAIUL42CQ2UTNANLMA%2F20180603%2Fap-southeast-1%2Fs3%2Faws4_request&X-Amz-Date=20180603T073147Z&X-Amz-SignedHeaders=host&X-Amz-Expires=600&X-Amz-Signature=71cbff37de3ea3a8855e64f650162862836603acc7a59dfb3721758e2dd0bf67)







## Iteration Conclusions
We have a delay  with our schedule, it took us too much time the connection python to IoT device due the device was not support python.
We Decided that we have to create each sensor own class, so we will have to deal with it in the next iteration. 


## Next Iteration:
[Iteration 3](https://github.com/itamargs/Iot_Project/wiki/Iteration-3---SaC)
   
