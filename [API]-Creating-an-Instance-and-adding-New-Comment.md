			CommentWorkItem commentWorkItem = new CommentWorkItem();
			commentWorkItem.setTitle("Message");
			commentWorkItem.setWriter(session.getUser());
			//commentWorkItem.setInstId(new Long(instanceId));  // if instanceId is not provided, create a new instance.


			MetaworksRemoteService.autowire(commentWorkItem);

			try {
				commentWorkItem.add();
			} catch (Exception e) {
				throw new RuntimeException(e);
			}
