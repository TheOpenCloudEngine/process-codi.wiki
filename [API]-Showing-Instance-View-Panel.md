		IInstance instance = new Instance();
		instance.setTopicId(getResourcePath());
		instance.select();

		if(!instance.next()){
			throw new Exception("No instance");
		}

		InstanceView instanceView = new InstanceView();

		MetaworksRemoteService.autowire(instanceView);
		instanceView.load(instance);

		MetaworksRemoteService.wrapReturn(new Popup(instanceView));//, 300, 500, "Feed on " + getResourceName()));
