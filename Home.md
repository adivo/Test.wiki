`@Transactional(readOnly = true)
	public User getUserWithAuthorities(final Long id) {
		final User user = userRepository.findOne(id);
		user.getAuthorities().size(); // eagerly load the association
		return user;
	}`Welcome to the Test wiki!