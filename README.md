
private async void ButtonSaveData_Click(object sender, EventArgs e)
{
    try
    {
        string disc = textBoxDiscription.Text;
        using (SQLiteCommand commandUpdate = new SQLiteCommand(
            $"UPDATE [{Table_requests.main}] " +
            $"SET [{Table_requests.discription}] = @disc " +
            "WHERE [id] = @id", DB))
        {
            commandUpdate.Parameters.AddWithValue("@disc", disc);
            commandUpdate.Parameters.AddWithValue(
                "@id", Convert.ToInt32(DataRequests.Kod));
            int rows = await commandUpdate.ExecuteNonQueryAsync();
            if (rows == 0)
            {
                MessageBoxUI.Show(
                    "Заявка не найдена. Описание не сохранено.",
                    "Сохранение",
                    "Error");
                return;
            }
        }
        DataRequests.Discription = disc;
        File.AppendAllText(
            Logs.file,
            $"[Редактирование заявки] {DataUsers.Initials} " +
            $"отредактировал(а) описание заявки №{DataRequests.Kod} " +
            $"({thisDay:dd.MM.yyyy HH:mm})" +
            Environment.NewLine);
        TelegramForm.EditRequest(
            DataUsers.Initials,
            DataRequests.Tema,
            DataRequests.Type,
            DataRequests.User,
            DataRequests.Kabinet,
            DataRequests.Time,
            disc);
        MessageBoxUI.Show(
            "Описание успешно сохранено!",
            "Сохранение",
            "Accept");
        Close();
    }
    catch (Exception ex)
    {
        MessageBoxUI.Show(
            ex.Message,
            "Ошибка сохранения описания",
            "Error");
    }
}
