	public List<ReportListModel> getReportList() {

		return reportListRepository.findAll();
	}

	public void save(ReportListModel product) {

		reportListRepository.save(product);
	}

	public ReportListModel get(long id) {

		return reportListRepository.findById(id).get();
	}